Welcome to the my_simple_slider wiki!

Created with CodeSandbox

You can see the demo here: https://codesandbox.io/s/github/sona9090/my_simple_slider

This is a simple slider.


_**How to initialize?**_

**slider.slider(sliderData);**

where slider is an element.



sliderData is an **object** which contains the slider parameters. For example:

_let sliderData = {_

_sliderContent: sliderContent,_

_slidesToShow: 3,_

_gap: 15_

_};_



**sliderContent** - represents the content of a slider. It should contain the .slider-wrapper element.

For example:

_let sliderContent = `_
  _<div class="slider_wrapper">_
    _${data_
      _.map((item, key) => {_
        _return `_
    _<a href="${item.link}" class="slide">_
      _<img src="images_slider/${key + 1}.jpg" />_
    _</a>_
  _`;_
      _})_
      _.join("\n")}_
  _</div>_
_`;_


**slidesToShow** - is the quantity of slides to be displayed, type: Number.


**gap** - is the gap between the slides in pixels, type: Number.
