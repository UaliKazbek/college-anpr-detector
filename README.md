# college-anpr-detector
Проект по детекции автомобильных номерных знаков с использованием YOLO. Данные были собраны и размечены вручную. Модель обучалась для задачи локализации номера на изображении/видеокадре.

## Dataset
- Собрано: +-2300 изображений автомобилей
- Разметка: bounding boxes для номерных знаков
- Инструмент разметки: makensense
- Разделение: train / val / test

## Model
- Модель: YOLOv8n 
- Выбрал ее потому что маленькая и не требовательная
- input size: 1280px
- epochs: 100
- batch size: 8
- optimizer: AdamW
- lr: 0.003

## Weights
weights - https://drive.google.com/drive/folders/1U0-6bhdVYqrYqSVclMe4BQqkwZloRmKe?usp=drive_link

## Results
- mAP50: 0.989
- mAP50-95: 0.749
- precision: 0.964
- recall: 0.970

![labels](val_batch1_labels.jpg)
