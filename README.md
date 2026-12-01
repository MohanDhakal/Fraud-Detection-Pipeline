# How to Run the Project

Follow the steps below to set up and run the project locally.

## 1. Clone the Repository

Clone this repository to your local machine:

```bash
git clone https://github.com/MohanDhakal/Fraud-Detection-Pipeline
```

Then enter the project directory:

```bash
cd <project-directory>
```

## 2. Install Docker

Make sure Docker is installed and running on your machine.

You can verify the installation with:

```bash
docker --version
docker compose version
```
## 3. Add .env file to the root of your project and add below configuration

```bash
POSTGRES_HOST=postgres
POSTGRES_PORT=port
POSTGRES_DB=fraud_detection
POSTGRES_USER=postgres
POSTGRES_PASSWORD=test@50
```
## 4. Start the Project

From the root directory of the project, start the required services:

```bash
docker compose up --build -d
```

Verify that all required containers are running:

```bash
docker ps
```

Make sure the required project containers are up and running before proceeding.

## 5. Verify the Kafka Connect / Debezium Connection

Check that Kafka Connect is running:

```bash
curl http://localhost:8083/
```

A successful response should look similar to:

```json
{
  "version": "3.9.0",
  "commit": "a60e31147e6b01ee",
  "kafka_cluster_id": "5L6g3nShT-eMCtK--X86sw"
}
```

You can also verify that the Debezium connector plugin is available:

```bash
curl http://localhost:8083/connector-plugins
```

The response should contain the PostgreSQL Debezium connector.

## 6. Register the Debezium Connector

From the project root directory, register the PostgreSQL connector using the configuration file:

```bash
curl -X POST   -H "Content-Type: application/json"   --data "@debezium/postgres-connector.json"   http://localhost:8083/connectors
```

The connector configuration is stored in:

```text
debezium/postgres-connector.json
```

## 7. Check the Connector Status

Verify that the connector has started successfully:

```bash
curl http://localhost:8083/connectors/postgres-connector/status
```

The response should show:

```text
connector - state: RUNNING
task - state: RUNNING
```

The connector configuration should correspond to the configuration defined in:

```text
debezium/postgres-connector.json
```

## 8. Start the Producer and Consumers

The project uses `src/main.py` to start the producer and consumers.

Run the following command in **three separate terminals**:

```bash
docker exec -it python_container_name python3 src/main.py
```

Select the following options:

| Terminal | Option | Process |
|---|---:|---|
| First Terminal | `1` | Producer |
| Second Terminal | `2` | Consumer 1 |
| Third Terminal | `3` | Consumer 2 |

### Important

Start the processes in this order:

1. Start **Producer 1** → enter `1`
2. Start **Consumer 1** → enter `2`
3. After confirming that both are running, start **Consumer 2** → enter `3`

## 9. Verify Fraud Detection

The project setup is now ready.

Monitor the application logs to verify that transactions are being processed and that fraudulent transactions are detected.

The fraud detection output should appear in the consumer logs, as shown in the screenshot below.

![sample output](./fraud_detector.png)

## 10. Additional Cloud Setup[AWS]

In this stage, our consumer 2 will send transactions received from debezium via kafka topic to Amazon S3 for further processing. To enable such feature follow below steps:
1. Login/Signup to your AWS account with your suitable reason.
2. Create a general storage bucket in AWS S3
3. Create an IAM User that can upload data to the bucket using AWS Client APIs.
    A sample permission policy for the role, would look like this
    ```
    {
    "Version": "2012-10-17",
    "Statement": [
          {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::raw-transactions-364077344368-ap-southeast-2-an/transactions/*"
         }
        ]
    }
    ```
4. Now configure AWS CLI in your local machine 

    ```
    aws configure --profile profile-name
    Configure these values one by one

    AWS Access Key ID [None]: 
    AWS Secret Access Key [None]: 
    Default region name [None]:
    Default output format [None]:
    ```
5. Confirm identity using below command

    ```
    aws sts get-caller-identity --profile cdc-uploader
    ```

    Excepected Output
    ```
    {
        "UserId": "XXXXXXXXXXXXXXX",
        "Account": "11111111111111",
        "Arn": "arn:aws:iam::11111111:user/transactions-uploader"
    }
    ```
6. Make aws credentials available to docker by setting up additional parameters as below

#### Updated docker configuration after aws setup
    ```
    python:
        build:
        context: .
        dockerfile: Dockerfile
        env_file:
        - .env
        depends_on:
        - kafka
        - postgres
        - connect
        environment: 
        POSTGRES_HOST: postgres
        POSTGRES_PORT: 5432
        KAFKA_HOST: kafka
        KAFKA_PORT: 9092
        AWS_PROFILE: cdc-uploader
        AWS_REGION:  ap-southeast-2
        AWS_DEFAULT_REGION:  ap-southeast-2
        AWS_SHARED_CREDENTIALS_FILE: /aws-config/credentials
        AWS_CONFIG_FILE: /aws-config/config
        AWS_PAGER: ""
        volumes:
        - ${HOME}/.aws:/aws-config:ro
        healthcheck:
        test: ["CMD", "python", "-c", "print('Python is healthy')"]
        interval: 5s
        timeout: 3s
        retries: 2
        start_period: 5s

    ```

7. Finally Test the S3 Connection and Upload transactions to S3 as done in the CloudService class.

    #### 1.  Setup connection

    ```
    def setup_s3_client():
        session = boto3.Session(profile_name=_AWS_PROFILE)
        return session.client("s3", region_name=_AWS_REGION)
    ```
    #### 2.  Test Caller Identity

       def test_caller_identity(self):
        session = boto3.Session(profile_name=_AWS_PROFILE)
        available_profiles = session.available_profiles
        print(f"AvailableProfiles: {available_profiles}")
    #### 3.  Upload to S3
    ```
        def upload_to_s3(
        self,
        data: dict,
        psp_name: str,
        client,
    ) -> dict[str, Any]:
        timestamp = datetime.now(timezone.utc)
        object_key = (
            f"transactions/"
            f"psp={psp_name}/"
            f"year_month={timestamp.strftime('%Y-%m')}/"
            f"{uuid4().hex}.json"
        )
        json_data = json.dumps(data, default=str)
        if client is None:
            return {"error": "Please setup the s3 client first"}
        try:
            response = client.put_object(
                Bucket=_S3_BUCKET,
                Key=object_key,
                Body=json_data.encode("utf-8"),
                ContentType="application/json",
            )
            status_code = response.get("ResponseMetadata", {}).get("HTTPStatusCode")
            logger.info(
                "S3 upload successful | bucket=%s | key=%s | status=%s",
                _S3_BUCKET,
                object_key,
                status_code,
            )
            return {"msg": response.get("ResponseMetadata", {})}

        except ClientError as e:
            return {"error": e}
        except BotoCoreError as e:
            return {"error": e}
        except Exception as e:
            return {"error": "Unexpected Failure while uplaoindg CDC event to aws"}
    ```