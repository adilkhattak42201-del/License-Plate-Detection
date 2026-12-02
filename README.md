<p align="center">
  <img src="banner.svg" width="100%" alt="License Plate Detection — YOLOv8 and OpenCV pipeline for vehicle plate detection" />
</p>

# License Plate Detection

Vehicle license plate detection with **YOLOv8** and **OpenCV**, trained and evaluated on an annotated plate dataset.

## Pipeline

1. Dataset audit — image quality, bounding-box statistics and integrity checks
2. Train YOLOv8n on the annotated dataset
3. Run detection on images and video with OpenCV
4. Save the best weights to `best.pt`

## Files

| File | Description |
|---|---|
| `licence_number_plyte.ipynb` | Training and detection notebook |
| `best.pt` | Trained YOLOv8 weights |
| `license_plate_bbox_statistics.csv` | Bounding-box statistics |
| `license_plate_image_quality.csv` | Image quality report |
| `license_plate_integrity_audit.csv` | Dataset integrity audit |
| `license_plate_dataset_analysis.csv` | Dataset summary |
| `results.csv` | Training results |

## Requirements

```bash
pip install ultralytics opencv-python pandas matplotlib jupyter
```

## Run

```bash
jupyter notebook licence_number_plyte.ipynb
```

## Next steps

- Add OCR (for example Tesseract or EasyOCR) to read the plate characters
- Fine-tune on more regional plate styles

## Author

**Muhammad Adil** — AI & Data Science, SZABIST ZABTech, Karachi
[GitHub](https://github.com/adilkhattak42201-del) · [LinkedIn](https://www.linkedin.com/in/muhammad-adil-744b2a35a/) · [Email](mailto:adilkhattak42201@gmail.com)
