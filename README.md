# PneumoVision — Pediatric Pneumonia Detection

**COMP 5112 — Research Methodology in Computer Science | Lakehead University**

## Project Overview

PneumoVision investigates pediatric pneumonia detection from chest X-ray images using ensemble deep learning and explainable AI. The project combines multiple convolutional neural network architectures to support image classification and visualization of model predictions.

## Complete Project Files

[Access the complete PneumoVision project on Google Drive](https://drive.google.com/drive/folders/17XBUL-1VAtnXo22kheUAjS2xcZeY62NK?usp=drive_link)

## Why the project is hosted on Google Drive

The project includes source code, research notebooks, trained deep learning model weights, datasets and supporting resources. Several trained model files are large, making conventional GitHub uploads impractical.

- GitHub's standard Git individual file limit is 100 MiB.
- GitHub's maximum size for a single push is 2 GiB (2,048 MiB).
- Our initial upload attempted to transfer 3.60 GiB (approximately 3,686 MiB) and failed with HTTP 408.
- Even after removing some large files, the second attempted upload was 2.18 GiB (approximately 2,232 MiB) and failed with HTTP 500.

Git LFS offers an alternative for large model files, but additional storage and bandwidth beyond the included quota may incur charges. Rather than reorganizing the project around Git LFS or potentially purchasing additional storage, we chose to use Google Drive storage through our Lakehead University-provided Google account.

This allows us to share the complete project in one location without splitting the model files across multiple uploads. The GitHub repository serves as an access point for the project.

## Access Instructions

1. Open the Google Drive link above.
2. Sign in using an authorized Google account, preferably your Lakehead University account.
3. Download the project folder or the required research files.
4. Refer to the project documentation for setup and execution instructions.

## References

- [GitHub push size limits](https://docs.github.com/en/get-started/using-git/troubleshooting-the-2-gb-push-limit)
- [GitHub large file restrictions](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- [Git LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)
