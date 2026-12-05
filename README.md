# Python API to Amazon S3 Automation

A Python-based data transfer workflow that retrieves information from a public REST API, stores responses as timestamped JSON files, and automates uploads and downloads through Amazon S3 using Boto3.

## Problem Statement

Transferring data from REST APIs into cloud storage manually creates repetitive operational work and makes it harder to verify whether files have been transferred successfully.

A reliable workflow needs to handle API communication, local file generation, cloud storage operations, error handling, and data integrity checks.

## Solution

This project implements an automated API-to-S3 workflow using Python.

The application retrieves sample data from JSONPlaceholder, saves the response locally as a timestamped JSON file, and uploads the generated file to an Amazon S3 bucket.

A separate download utility retrieves S3 objects, while SHA-256 checksums provide a way to verify downloaded files against their original local copies.

Automated unit tests and GitHub Actions provide repeatable validation of the application workflow.

## Architecture

![Python API to S3 Architecture](docs/diagrams/python-api-s3-architecture.png)

### Architecture Workflow

1. **API Integration:** Requests retrieves sample posts from JSONPlaceholder.
2. **Data Processing:** Python processes the API response and prepares JSON output.
3. **Local Storage:** The generated response is saved as a timestamped JSON file in `data/`.
4. **S3 Upload:** Boto3 transfers the generated file to the configured Amazon S3 bucket.
5. **S3 Download:** A separate utility downloads an existing S3 object.
6. **Integrity Verification:** SHA-256 checksums can be used to compare downloaded files with their originals.
7. **Automated Testing:** Python `unittest` and mocks validate application and upload functionality.
8. **Continuous Integration:** GitHub Actions executes the test suite on pushes and pull requests targeting `main`.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3 | Application logic and automation |
| Requests | REST API communication |
| JSON | Data serialization and storage |
| Boto3 | AWS SDK for Python |
| Amazon S3 | Cloud object storage |
| AWS IAM | Identity and access management |
| SHA-256 | File integrity verification |
| unittest | Automated testing |
| unittest.mock | Mocking external dependencies |
| GitHub Actions | Continuous integration |
| Git and GitHub | Version control and repository management |

## Project Structure

```text
python-api-s3-automation/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   ├── main.py
│   ├── s3_upload.py
│   └── s3_download.py
├── tests/
│   ├── test_main.py
│   └── test_s3_upload.py
├── requirements.txt
├── .gitignore
└── README.md
```

Generated JSON files and downloaded objects are excluded from Git through `.gitignore`.

## Screenshots

| GitHub Actions CI | Successful API-to-S3 Workflow |
|:---:|:---:|
| ![GitHub Actions CI](docs/screenshots/github-actions-ci.png) | ![Successful workflow](docs/screenshots/successful-workflow.png) |
| Automated Tests | Amazon S3 Objects |
| ![Automated tests](docs/screenshots/automated-tests.png) | ![S3 objects](docs/screenshots/s3-objects.png) |

## Prerequisites

- Python 3
- An AWS account
- An existing Amazon S3 bucket
- AWS credentials configured through a supported Boto3 credential provider
- Git
- Internet connectivity for the public API

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/umararshad0/python-api-s3-automation.git
cd python-api-s3-automation
```

### 2. Create a Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## AWS Configuration

The application uses Boto3 to communicate with Amazon S3.

### Configure AWS Credentials

One supported configuration method is the AWS CLI:

```bash
aws configure
```

This configures the credentials and default region used by AWS tools and Boto3.

Alternatively, use an appropriate IAM role or another supported credential provider.

### Application Configuration

Default settings:

| Setting | Default |
|---|---|
| S3 bucket | `python-api-s3-automation-umar-2026` |
| AWS region | `eu-north-1` |
| Bucket override | `S3_BUCKET_NAME` |
| Region override | `AWS_REGION` |

To use a different bucket:

```bash
export S3_BUCKET_NAME="your-s3-bucket-name"
```

To override the AWS region:

```bash
export AWS_REGION="eu-north-1"
```

The upload and download scripts use these settings to identify the target bucket and region.

### IAM Permissions

The AWS identity used by the application requires appropriate permissions for the configured bucket.

At minimum, the documented upload and download operations require:

- `s3:PutObject`
- `s3:GetObject`

Restrict these permissions to the required bucket and object paths wherever possible.

**Security:** Never commit AWS access keys, secret keys, or other credentials to the repository. Keep credentials outside source code and use IAM roles or other supported credential providers where appropriate.

## Running the Application

Start the complete API-to-S3 workflow:

```bash
python src/main.py
```

The application performs the following operations:

1. Fetches 100 sample posts from JSONPlaceholder.
2. Saves the API response as a timestamped JSON file in `data/`.
3. Uploads the generated file to the configured S3 bucket.
4. Reports whether the workflow completed successfully.

API endpoint:

[JSONPlaceholder Posts API](https://jsonplaceholder.typicode.com/posts)

## Downloading an S3 Object

The project includes a separate S3 download utility.

Set `S3_OBJECT_KEY` to an object that exists in the configured bucket.

To select the newest locally generated JSON file:

```bash
export S3_OBJECT_KEY="$(basename "$(ls -t data/posts-*.json | head -n 1)")"
```

Run the download script:

```bash
python src/s3_download.py
```

The utility downloads the selected object into:

```text
data/downloads/
```

The download operation requires AWS credentials with `s3:GetObject` permission.

## Data Integrity Verification

SHA-256 checksums provide a way to verify that a downloaded object matches its original local file.

The verification process is:

1. Calculate the SHA-256 checksum of the original JSON file.
2. Download the corresponding object from S3.
3. Calculate the SHA-256 checksum of the downloaded file.
4. Compare both checksum values.

Matching checksums indicate that the compared files have identical contents.

This provides an integrity check independent of whether the S3 upload or download command reported success.

## Automated Testing

Run the complete test suite:

```bash
python -m unittest discover -s tests -v
```

The tests cover:

- Successful API data retrieval
- API connection failure handling
- JSON file creation
- Successful S3 upload
- Missing local file handling
- S3 upload error handling

AWS and API calls are mocked during unit testing. The test suite therefore does not require live AWS operations or external API requests.

## Continuous Integration

GitHub Actions automatically validates the project through its CI workflow.

**Workflow configuration:**

`.github/workflows/ci.yml`

The workflow runs when:

- Code is pushed to the `main` branch.
- A pull request targets the `main` branch.

The pipeline:

1. Checks out the repository.
2. Sets up the Python environment.
3. Installs project dependencies.
4. Executes the automated unit tests.
5. Reports the workflow result through GitHub Actions.

## Security Considerations

- AWS credentials are not stored in the repository.
- Generated data files are excluded through `.gitignore`.
- S3 Block Public Access should remain enabled unless public access is explicitly required.
- IAM permissions should follow the principle of least privilege.
- Bucket access should be limited to the application operations that are required.
- Secrets should be managed through supported credential providers rather than hardcoded values.

## Engineering Areas

- REST API integration using Python Requests
- JSON data processing and serialization
- Timestamped local file generation
- AWS S3 object uploads and downloads
- Boto3 configuration and credential management
- AWS IAM permissions
- SHA-256 file integrity verification
- Exception handling and error reporting
- Unit testing with `unittest`
- Mocking external services
- GitHub Actions CI automation
- Git-based version control

## Potential Enhancements

- Configurable API endpoints
- Support for multiple API data sources
- Automatic retry and backoff for failed requests
- S3 object versioning
- Server-side encryption configuration
- Structured application logging
- Scheduled API-to-S3 execution
- CloudWatch monitoring and alerting
- Infrastructure provisioning through Terraform

## Project Outcome

Python API to Amazon S3 Automation implements a repeatable data transfer workflow connecting a public REST API with AWS object storage.

The project combines API integration, local JSON processing, cloud storage operations, file integrity verification, automated testing, and continuous integration into a single Python-based workflow.

## Author

**Umar Arshad** · [GitHub](https://github.com/umararshad0)
