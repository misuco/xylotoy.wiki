# Welcome to the xylotoy wiki!

## What is a button transition?

When you move from one key (button) to another without releasing, you would want the new button to be pressed. That in fact is not the case, when you have a QML MultitouchArea for each button. Instead the Multitouch Event remains in the field, where the touch event was pressed and generates over the border or even negative x7Y coordinates. That is, why the play area is realized in one single MultitouchArea and the C++ controller figures out, which key is pressed.