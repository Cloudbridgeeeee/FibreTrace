# FibreTrace: proposed AWS architecture

FibreTrace is designed on AWS to bring defect images, scanned quality records and machine data together securely, keep each mill's data separate, and update factor rankings as new rolls are inspected.

## Request flow

1. Photos and sheets
2. Amazon S3
3. Textract
4. Glue join
5. SageMaker AI
6. DynamoDB
7. Engineer review
8. Bedrock draft

## Services

### Amazon S3

**Role:** Store images and records

Holds defect photos, inspection sheets, batch cards and machine exports, encrypted at rest and separated per mill.

### Amazon Textract

**Role:** Read scanned quality records

Extracts roll numbers, defect grades, lot numbers and recipe fields from scanned inspection sheets and handwritten batch cards.

### AWS Glue

**Role:** Join batch and machine data

Cleans and joins defect, batch, recipe and machine-setting records so every roll has one connected history.

### Amazon SageMaker AI

**Role:** Defect and factor models

Trains and hosts the defect image classifier and the models that rank contributing factors, evaluated against engineer-confirmed causes.

### Amazon DynamoDB

**Role:** Keep findings and decisions

Stores defect labels, ranked factors, investigation steps and engineer decisions with a full history for each roll.

### Amazon Bedrock

**Role:** Draft investigation steps

Drafts plain-language investigation steps and quality briefs from the ranked evidence, always edited by an engineer.

## Principles

- **Evidence first**. Every ranked factor links to the rolls and records behind it.
- **Association, not verdict**. Rankings show what stands out; engineers confirm the cause.
- **Mill data stays yours**. Each mill's records are kept separate and never shared.

## Safeguards

- **Engineers confirm causes**. FibreTrace ranks likely factors. A quality engineer confirms every root cause.
- **No automatic batch decisions**. Accepting, regrading or rejecting a batch stays with your quality staff.
- **Processes, not people**. Factors are materials, recipes and settings. FibreTrace is not used to blame operators.
- **Secure production data**. Encrypted storage, per-mill separation and full access logs.

## MVP scope

We start with one production line or dye range and its recent defect photos, inspection sheets, batch cards and machine logs. FibreTrace classifies defects and ranks factors, and your engineers review each one, so we can measure how quickly recurring defects are traced.

- Defect photo and sheet upload
- Six defect classes
- Batch and machine linking
- Ranked contributing factors
- Monthly quality brief
