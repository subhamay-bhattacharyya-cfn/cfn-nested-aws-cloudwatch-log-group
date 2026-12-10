## [unreleased]

### 🚀 Features

- Implement initial version of CloudWatch Log Group template with flexible configuration for retention and encryption
- Add CustomLogGroupName parameter for AWS service log groups
- Update CI workflow description and parameters for CloudWatch Log Group

### 🐛 Bug Fixes

- Correct template and parameter file paths in stack configuration
- Update KMS key parameter to use alias format in CloudFormation parameters
- Update GitHub Actions runner from ubuntu-26.04 to ubuntu-latest
- Update CI workflow to use ubuntu-26.04 and change KMS key parameter to ARN format
- Revert KmsKeyIdOrAlias to use alias format in parameters.json
- Clear KmsKeyIdOrAlias value in parameters.json
- Set KmsKeyIdOrAlias to "SB-KMS" in parameters.json
- Update KmsKeyIdOrAlias to use alias format in parameters.json
- Update KmsKeyIdOrAlias to use KMS key ARN format in parameters.json
- Update log group naming convention to use hyphens instead of slashes

### 📚 Documentation

- Document KMS ARN requirement for CloudWatch Logs encryption

### 🚜 Refactor

- Update KMS key parameter to support alias and ARN formats in CloudFormation templates

### ⚙️ Miscellaneous Tasks

- Remove semantic release configuration and related scripts
