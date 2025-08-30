The interaction with the plugin happens in the napari viewer. The control of the plugin parameters is done in the plugin widget, and the interaction with the labels and original images takes advantage of the napari built-in tools, specially those related to label layers. The plugin and the napari interface structure can be seen in the following image.

<img width="1000" alt="Plugin Structure" src="https://github.com/user-attachments/assets/2d223da6-d0cf-470a-af36-92c64d6d4694" />

# Layers
The images are loaded onto the plugin from a layer. This layer can consist of a single [Image Layer](https://napari.org/stable/howtos/layers/image.html) or of a Stack of Image Layers.

# Plugin Widget
This is the part of the interface that is specific to this plugin and it is structured in the following order:
- General Controls
- Prediction
- Counting
- Tuning

## General Controls
<img width="552" height="216" alt="General Controls" src="https://github.com/user-attachments/assets/68cecb86-6227-4ecc-b5bb-b6b9a1898751" />

Choose the image layer (image or image stack), the model and the compression size, i.e., the size to which the image(s) will be resized before being fed to the model.

## Prediction
<img width="552" height="372" alt="Prediction" src="https://github.com/user-attachments/assets/49a2ef49-57d0-4b0d-bf92-84daf0481465" />

## Counting
<img width="552" height="316" alt="Counting" src="https://github.com/user-attachments/assets/3e842bbd-2cea-4057-9d3b-22f3fc9d1507" />

## Tuning
<img width="552" height="316" alt="Tuning" src="https://github.com/user-attachments/assets/e7f637f1-2bb8-45b4-a40a-5a5dbae67962" />

# Label Controls