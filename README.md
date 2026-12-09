# DocACE_Real

DocACE_Real is a benchmark for document appearance enhancement under mixed degradations.

## Dataset examples

Input (left) and GT (right).

![Case004 Input and GT](assets/DocACE_Real_Case004.png)

![Case008 Input and GT](assets/DocACE_Real_Case008.png)

![Case028 Input and GT](assets/DocACE_Real_Case028.png)

## Dataset

[Hugging Face](https://huggingface.co/datasets/Zihan-Huang/DocACE_Real)

## Access application

The dataset is available for non-commercial academic research.

1. Download the [application form](application-form/Application-Form-for-Using-DocACE_Real.docx) and [research use commitment](application-form/Legal-Commitment-for-Using-DocACE_Real.docx).
2. Complete both documents, obtain the applicant's and responsible team leader's signatures and the institution or department stamp, and prepare 1–2 relevant publications from the past six years.
3. Submit the signed documents to the SCUT DLVC Lab for review. Approved applicants receive the decompression password by email.

## File structure

```text
DocACE_Real120/
  images/
    Case001_Input.jpg
    Case001_GT.png
    ...
    Case120_Input.jpg
    Case120_GT.png
  annotations/
    Case001_Input.json
    Case001_GT.json
    ...
    Case120_Input.json
    Case120_GT.json
    gt.json
    gt_hq.json
    summary.json
    issues.json
    text/
      Case001_GT.txt
      ...
      Case120_GT.txt
  manifest.jsonl
  manifest.csv
  README.md
```
