# Storage Replicación multi-región de S3 (CRR) con control de versiones

## Objetivo

Configurar **Cross-Region Replication (CRR)** entre dos buckets S3 en regiones distintas, con versionado activado en ambos (requisito obligatorio de CRR), y entender los matices de qué se replica automáticamente y qué no — un punto que genera bastante confusión en arquitecturas de disaster recovery reales.

## Por qué CRR y no simplemente "hacer backup"

CRR no es un backup tradicional — es una **réplica activa y casi en tiempo real** pensada para:

- **Disaster Recovery (DR)**: si la región origen sufre una interrupción, los datos ya están disponibles en otra región.
- **Cumplimiento normativo**: algunas normativas exigen que los datos residan también en una región específica (o fuera de una específica).
- **Latencia para usuarios globales**: servir contenido desde la región más cercana al usuario final.

## Arquitectura de la práctica

```
Región Origen (eu-west-1)                    Región Destino (eu-central-1)
┌─────────────────────────┐                  ┌─────────────────────────┐
│  Bucket Origen           │   Replicación    │  Bucket Destino          │
│  (versionado activo)     │ ───────────────► │  (versionado activo)     │
│                          │   CRR + IAM Role │                          │
└─────────────────────────┘                  └─────────────────────────┘
```

## Paso 1: Plantillas CloudFormation

Esta práctica necesita desplegarse en **dos regiones**. Para mantenerlo simple y didáctico se usan **dos plantillas separadas** desplegadas manualmente — refleja mejor cómo se hace en la práctica real, donde cada región suele gestionarse como un stack independiente.

### Plantilla A — Bucket destino (desplegar primero, en la región de réplica)

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Practica 7 - Storage: CRR - Bucket DESTINO (desplegar en la region de replica).

Parameters:
  BucketNameSuffix:
    Type: String
    Default: 'demo001'

Resources:

  DestinationBucket:
    Type: 'AWS::S3::Bucket'
    Properties:
      BucketName: !Sub 'practica7-crr-destino-${BucketNameSuffix}'
      VersioningConfiguration:
        Status: 'Enabled'
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: 'AES256'

Outputs:
  DestinationBucketArn:
    Value: !GetAtt DestinationBucket.Arn
  DestinationBucketName:
    Value: !Ref DestinationBucket
```

Despliega esto en **`eu-central-1`** (Frankfurt), como región destino distinta a la habitual (`eu-west-1`):

```bash
aws cloudformation deploy --template-file practica7-destino.yaml --stack-name Practica7-CRR-Destino --region eu-central-1 --capabilities CAPABILITY_NAMED_IAM --parameter-overrides BucketNameSuffix=$(date +%s)
```

Guarda el ARN del bucket destino:

```bash
DEST_BUCKET_ARN=$(aws cloudformation describe-stacks --stack-name Practica7-CRR-Destino --region eu-central-1 --query "Stacks[0].Outputs[?OutputKey=='DestinationBucketArn'].OutputValue" --output text)
DEST_BUCKET_NAME=$(aws cloudformation describe-stacks --stack-name Practica7-CRR-Destino --region eu-central-1 --query "Stacks[0].Outputs[?OutputKey=='DestinationBucketName'].OutputValue" --output text)

echo "Bucket destino: $DEST_BUCKET_NAME"
echo "ARN destino: $DEST_BUCKET_ARN"
```

### Plantilla B — Bucket origen + configuración de replicación (desplegar en la región habitual)

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Practica 7 - Storage: CRR - Bucket ORIGEN con configuracion de replicacion.

Parameters:
  BucketNameSuffix:
    Type: String
    Default: 'demo001'
  DestinationBucketArn:
    Type: String
    Description: 'ARN del bucket destino, obtenido del stack desplegado en la otra region'

Resources:

  ReplicationRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'Practica7-CRR-Replication-Role'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: 's3.amazonaws.com'
            Action: 'sts:AssumeRole'
      Policies:
        - PolicyName: 'ReplicationPolicy'
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - 's3:GetReplicationConfiguration'
                  - 's3:ListBucket'
                Resource: !Sub 'arn:aws:s3:::practica7-crr-origen-${BucketNameSuffix}'
              - Effect: Allow
                Action:
                  - 's3:GetObjectVersionForReplication'
                  - 's3:GetObjectVersionAcl'
                  - 's3:GetObjectVersionTagging'
                Resource: !Sub 'arn:aws:s3:::practica7-crr-origen-${BucketNameSuffix}/*'
              - Effect: Allow
                Action:
                  - 's3:ReplicateObject'
                  - 's3:ReplicateDelete'
                  - 's3:ReplicateTags'
                Resource: !Sub '${DestinationBucketArn}/*'

  OriginBucket:
    Type: 'AWS::S3::Bucket'
    DependsOn: ReplicationRole
    Properties:
      BucketName: !Sub 'practica7-crr-origen-${BucketNameSuffix}'
      VersioningConfiguration:
        Status: 'Enabled'
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: 'AES256'
      ReplicationConfiguration:
        Role: !GetAtt ReplicationRole.Arn
        Rules:
          - Id: 'ReplicarDocumentosCriticos'
            Status: 'Enabled'
            Prefix: 'criticos/'
            Destination:
              Bucket: !Ref DestinationBucketArn
              StorageClass: 'STANDARD'
          - Id: 'ReplicarDocumentosGenerales'
            Status: 'Enabled'
            Prefix: 'generales/'
            Destination:
              Bucket: !Ref DestinationBucketArn
              StorageClass: 'STANDARD_IA'

Outputs:
  OriginBucketName:
    Value: !Ref OriginBucket
```

**Puntos clave de la plantilla:**

- **`DependsOn: ReplicationRole`** — el rol de replicación debe existir antes de que el bucket intente usarlo en su `ReplicationConfiguration`.
- **Versionado obligatorio en ambos buckets** — CRR **no funciona sin versionado**; es un requisito duro de S3, no una recomendación.
- **Dos reglas de replicación distintas**: la regla general replica todo hacia `STANDARD_IA` (más barato, ya que es una copia de respaldo/DR que no necesita acceso instantáneo constante), mientras que `criticos/` replica a `STANDARD` completo — un patrón real donde no todo el contenido tiene la misma prioridad de disponibilidad inmediata en destino.
- **El rol de replicación necesita permisos en ambos buckets**: lectura de versiones en origen, escritura de réplica en destino — este es el punto donde más fallos de permisos aparecen al configurar CRR por primera vez.

Despliega esta segunda plantilla en la región habitual:

```bash
aws cloudformation deploy --template-file practica7-origen.yaml --stack-name Practica7-CRR-Origen --region eu-west-1 --capabilities CAPABILITY_NAMED_IAM --parameter-overrides BucketNameSuffix=$(date +%s) DestinationBucketArn=$DEST_BUCKET_ARN
```

> ⚠️ Usa el **mismo sufijo** que en el bucket destino si se quieren nombres coherentes, o ajusta `BucketNameSuffix` según convenga — solo hay que asegurarse de que `DestinationBucketArn` apunte correctamente al bucket creado en el paso anterior.

## Paso 2: Sube objetos y observa la replicación

```bash
ORIGIN_BUCKET=$(aws cloudformation describe-stacks --stack-name Practica7-CRR-Origen --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='OriginBucketName'].OutputValue" --output text)

echo "Contenido de prueba CRR" > archivo-crr.txt

# Sube un objeto normal (va a la regla general, replica a STANDARD_IA)
aws s3 cp archivo-crr.txt s3://$ORIGIN_BUCKET/generales/normal.txt

# Sube un objeto "critico" (va a la regla especifica, replica a STANDARD)
aws s3 cp archivo-crr.txt s3://$ORIGIN_BUCKET/criticos/importante.txt
```

## Paso 3: Verifica el estado de la replicación

CRR **no es instantáneo** — puede tardar desde segundos hasta minutos (AWS ofrece **S3 Replication Time Control**, con SLA de 15 minutos, como opción de pago aparte si se necesita garantía de tiempo). Verifica el estado:

```bash
aws s3api head-object --bucket $ORIGIN_BUCKET --key generales/normal.txt --query "ReplicationStatus"
```

Se verá `PENDING` al principio y `COMPLETED` una vez replicado. Espera unos segundos y repite el comando.

## Paso 4: Confirma que el objeto llegó al destino

```bash
aws s3 ls s3://$DEST_BUCKET_NAME/ --region eu-central-1

aws s3api head-object --bucket $DEST_BUCKET_NAME --key generales/normal.txt --region eu-central-1 --query "{Clase:StorageClass}"
```

Debería verse `generales/normal.txt` con clase `STANDARD_IA` y `criticos/importante.txt` con clase `STANDARD` — confirmando que cada regla aplicó su propia clase de destino correctamente.

## Paso 5: El matiz clave — qué NO se replica automáticamente

Esto es fundamental de entender, porque genera sorpresas en producción real.

**5.1 — Los objetos existentes ANTES de activar CRR no se replican retroactivamente.** Solo se replican objetos subidos **después** de que la regla esté activa. (Existe **S3 Batch Replication** como mecanismo aparte para replicar contenido histórico, no cubierto por CRR estándar.)

**5.2 — Prueba del comportamiento con delete markers:**

```bash
# Borra el objeto en origen
aws s3 rm s3://$ORIGIN_BUCKET/generales/normal.txt

# Verifica en destino - por defecto, los delete markers se pueden replicar o no segun configuracion
aws s3 ls s3://$DEST_BUCKET_NAME/ --region eu-central-1
```

Cuando `DeleteMarkerReplication` no se especifica, el comportamiento puede variar — en esta plantilla no se define explícitamente, lo cual es un buen punto de discusión: en configuraciones de producción **sí conviene declararlo explícitamente** para no depender de comportamiento implícito:

```yaml
            DeleteMarkerReplication:
              Status: 'Enabled'  # o 'Disabled', segun el caso de uso
```

## Paso 6: Limpieza

> ⚠️ Limpia primero el contenido de ambos buckets (versiones + delete markers), luego los stacks — y en el orden correcto (origen antes que destino, para evitar problemas si CRR intenta escribir durante el borrado).

```bash
# Eliminar el Bucket a través de la consoal de AWS
Ir a la consola de AWS -> S3 -> vaciar y eliminar los Buckets creados.

# Borra ambos stacks (origen primero)
aws cloudformation delete-stack --stack-name Practica7-CRR-Origen --region eu-west-1
aws cloudformation delete-stack --stack-name Practica7-CRR-Destino --region eu-central-1

```
