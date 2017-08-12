# Tooltiper quick guide # 

## Introduction ## 

Hi! Tooltiper is just another simple jQuery tooltip plugin under the MIT license. In this quick guide you will read about its current status, features and see some examples of use. Nearly the same information is available in action on [Codepen](https://codepen.io/curveball/full/qXjGxO/).

## General information ## 

Tooltiper is a jQuery plugin, so in order to make it work [jQuery library](https://code.jquery.com/jquery/) (any version from 1.7.0 on) should be loaded first on the page. Then load this plugin and inside jQuery's ````````ready()```````` function Tooltiper can be called on selected elements. While Tooltiper hasn't been exhaustedly tested across all the browsers and platforms, I suppose, it is still quite safe to say that it works as long as jQuery library works. The customized styles you may apply to the tooltips are your concern as well.

## Features and examples of use ##

* Tooltip's content should be initially placed in universal ````````title```````` attribute of selected html element:

````````
<a href="https://github.com/xcurveballx/tooltiper" title="Tooltiper - jQuery Plugin">Tooltiper</a>
````````

* Tooltiper can be called with default settings like this:
````````
$('a').tooltiper();
````````

* Tooltiper supports either plain text or html content inside tooltips. Please, note that as of now there is no way to place AJAX calls or some fancy loaders inside:

````````
$('a').tooltiper({
    tooltipType: 'text' // or 'html'
});
````````
* A tooltip can be bound to either element or cursor:

````````
$('a').tooltiper({
    tooltipBound: 'element' // or 'cursor'
});
````````
* It is possible to set any class and choose any tag to be used for tooltips:

````````
$('a').tooltiper({
    tooltipClass: "js-tooltiper",
    tooltipElement: "span"
});
````````
* It is possible to customize tooltips' styles. Note that an object containing css property-value pairs should be passed in:
````````
$('a').tooltiper({
    tooltipCss: {"font-size": "15px", "color": "orange"}
});
````````
* Control over speed and appearence/disappearence mode of tooltips:

````````
$('a').tooltiper({
    tooltipAppearenceMode: 'fadeIn',     // "show", "fadeIn" or "slideDown"
    tooltipDisappearenceMode: 'fadeOut', // "hide", "fadeOut" or "slideUp"
    tooltipShowSpeed: 'fast',            // "fast", "normal" or "slow" or number of ms
    tooltipHideSpeed: 'fast'             // "fast", "normal" or "slow" or number of ms
});
````````
* Tooltiper is chainable. You can manipulate selected elements after you applied Tooltiper:

````````
$('a').tooltiper().on("click", function() { // some code });
````````
* You can define your own offset from element to tooltip too:
````````
$('a').tooltiper({
    tooltipOffset: 10 // 10px
});
````````
* Tooltips intelligently chooses its position around the element based on space available left/right/above/below the element.

## Feedback/suggestions ## 

That's all :) If you have improvements/suggestions, feel free to fork and then send me a pull request. If you want to give feedback or report an issue, leave comments/open issues.