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
<img src="uploads/41752b3f9d16b9286e871d5af1f4b019/General_Controls.png" alt="General Controls" width="300"/>

Choose the image layer (image or image stack), the model and the compression size, i.e., the size to which the image(s) will be resized before being fed to the model.

## Prediction
<img src="uploads/9596d8e7ee3030b28b68ec38a2fa3b4e/Prediction.png" alt="Prediction" width="300"/>


## Counting
<img src="uploads/8b6d20b224908a76031029ae4089967d/Counting.png" alt="Counting" width="300"/>

## Tuning
<img src="uploads/6a9f3a7dd12e337b947b915554ce2633/Tuning.png" alt="Tuning" width="300"/>

# Label Controls