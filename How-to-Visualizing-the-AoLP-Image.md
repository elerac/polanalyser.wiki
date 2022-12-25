When visualizing an AoLP image, it is often used to map them to the Hue of HSV color space. In this case, the DoLP image may be used at the same time; it is brighter when it corresponds to Saturation and darker when it corresponds to Value. This makes it easier to recognize the polarization state because the highly polarized areas are colored.

Polanalyser can visualize the AoLP image in three ways. The result of the visualization and the corresponding color maps are shown below. The color map corresponds to **AoLP for rotation angle** and **DoLP for radius**.

Try it with Polanalyser:
* [Visualizing the AoLP Image](https://github.com/elerac/polanalyser/blob/main/examples/calculate_stokes.py)
* [Create Color Map](https://github.com/elerac/polanalyser/blob/main/documents/create_AoLP_wheel.py)

## AoLP(Hue)

| AoLP(Hue) Image | Color Map |
|:-:|:-:|
|![](https://raw.githubusercontent.com/elerac/polanalyser/main/documents/dragon_IMX250MZR_AoLP.jpg)|![](https://github.com/elerac/polanalyser/blob/main/documents/AoLP_wheel_light.svg)|

```python
img_aolp_colored = pa.applyColorToAoLP(img_aolp)
```

## AoLP(Hue) + DoLP(Saturation)

| AoLP(Hue)+DoLP(Saturation) Image | Color Map |
|:-:|:-:|
|![](https://raw.githubusercontent.com/elerac/polanalyser/main/documents/dragon_IMX250MZR_AoLP_saturation.jpg)|![](https://github.com/elerac/polanalyser/blob/main/documents/AoLP_wheel_saturation_light.svg)|
```python
img_aolp_colored = pa.applyColorToAoLP(img_aolp, saturation=img_dolp)
```
## AoLP(Hue) + DoLP(Value)

| AoLP(Hue)+DoLP(Value) Image | Color Map |
|:-:|:-:|
|![](https://raw.githubusercontent.com/elerac/polanalyser/main/documents/dragon_IMX250MZR_AoLP_value.jpg)|![](https://github.com/elerac/polanalyser/blob/main/documents/AoLP_wheel_value_light.svg)|
```python
img_aolp_colored = pa.applyColorToAoLP(img_aolp, value=img_dolp)
```