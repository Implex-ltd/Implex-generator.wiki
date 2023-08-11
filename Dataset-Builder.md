# Dataset Builder

The Dataset Builder provides a set of tools to help you create and organize datasets for your project using the hcaptcha-model-factory.

## Update Models

You are encouraged to update models when challenges are added using [hcaptcha-model-factory](https://github.com/captcha-challenger/hcaptcha-model-factory).

**New**: You can now use a custom scraper and scrape at a rate of up to ~1,000 images per second.

## Getting Started

1. Create Folders:
   - Create an `output` folder.
   - Create `input/scrapper` and `input/unlabeled` folders.

2. Scrape Images:
   - Use `make scrape` in `scripts/Makefile` to scrape images. The scraped images will appear in the `assets/scrapped` folder.
   - Move the scraped folders from `assets/scrapped` to `scripts/datasetBuilder/input/scrapper`.

3. Model Accuracy:
   - To evaluate your model's accuracy, add the scraped images to `scripts/datasetBuilder/input/unlabeled`.

## Options

You can use the following options with the Dataset Builder:

1. `-c`: Remove invalid JPEG files.
2. `-p`: Label and sort images from the `unlabeled` folder using ONNX models (bad/yes).
3. `-l`: Label and sort images from the `scrapper` folder using ONNX models (bad/yes).
4. `-s`: Sort the parsed unlabeled dataset, removing images set to "yes" and organizing them into multiple folders.

## Additional Steps

1. Scrape Images:
   - Use `make scrape` to scrape images. The resulting dataset will be stored in the `assets/scrapped` folder.

2. Removing Invalid JPEG Files:
   - Utilize `scripts/remover.py` to remove invalid JPEG files, such as images with 0 bytes. This step helps prevent issues during training.

## Resources

For more information and detailed instructions, refer to the [hcaptcha-model-factory](https://github.com/captcha-challenger/hcaptcha-model-factory) repository.

---

This content provides a guide to using the Dataset Builder, explains the steps involved, and highlights options and additional steps for working with datasets. Please make sure to paste this content into a new page in your GitHub Wiki and format it using Markdown as needed.