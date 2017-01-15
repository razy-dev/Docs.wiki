Index of Make jQuery Plugin
* [[Finding evaluating plugins]]
* [[Basic plugin creation]]
* [[Advanced plugin concepts]]
* [[Writing Stateful plugins with widget factory]]

---
## Advanced plugin concepts ([원문보기](http://learn.jquery.com/plugins/advanced-plugin-concepts/))

### Provide Public Access to Default Plugin Settings
[[Basic plugin creation#accepting-options]] 에서 설명한 '기본값을 plugin 외부 변수로 정의 하는 방법' 입니다.
```javascript
// Plugin definition.
$.fn.hilight = function( options ) {
 
    // Extend our default options with those provided.
    // Note that the first argument to extend is an empty
    // object – this is to keep from overriding our "defaults" object.
    var opts = $.extend( {}, $.fn.hilight.defaults, options );
 
    // Our plugin implementation code goes here.
 
};
 
// Plugin defaults – added as a property on our plugin function.
$.fn.hilight.defaults = {
    foreground: "red",
    background: "yellow"
};

// This needs only be called once and does not
// have to be called from within a "ready" block
$.fn.hilight.defaults.foreground = "blue";

$( "#myDiv" ).hilight();  // use a blue foreground color 

// Override default by passing options to plugin method.
$( "#green" ).hilight({
    foreground: "green"   // use a green foreground color
});
```

### Provide Public Access to Secondary Functions as Applicable
외부 변수를 puligin 기본값 설정을 활용하여 플러그인을 확장하고 다른 사용자가 플러그인을 확장 할 수있는 흥미로운 방법입니다.  
예를 들어, 다음 예제는 하이라이트 텍스트를 포맷하는 "format"이라는 함수를 다른 사용자(또는 사용 시점에) 정의 할 수 있습니다.  
```javascript
// Plugin definition.
$.fn.hilight = function( options ) {
 
    // Iterate and reformat each matched element.
    return this.each(function() {
 
        var elem = $( this );
 
        // ...
 
        var markup = elem.html();
 
        // Call our format function.
        markup = $.fn.hilight.format( markup );
 
        elem.html( markup );
 
    });
 
};
 
// Define our format function.
$.fn.hilight.format = function( txt ) {
    return "<strong>" + txt + "</strong>";
};
```

### Keep Private Functions Private
```javascript
// Create closure.
(function( $ ) {
 
    // Plugin definition.
    $.fn.hilight = function( options ) {
        debug( this );
        // ...
    };
 
    // Private function for debugging.
    function debug( obj ) {
        if ( window.console && window.console.log ) {
            window.console.log( "hilight selection count: " + obj.length );
        }
    };
 
    // ...
 
// End of closure.
 
})( jQuery );
```
debug 메서드는 메서드가 정의된 'closure' 내부에서만 사용이 가능 합니다.

### Bob and Sue Problem
plugin에 너무 구체적이 옵션을 사용하여 확장성이 떨어진 경우에 대한 예시
* Bob and Sue ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#bob-and-sue))
* Do You See The Problem? ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#do-you-see-the-problem))
* A Better Model ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#a-better-model))
* Don't Create Plugin-specific Syntax ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#don-39-t-create-plugin-specific-syntax))
* Give Full Control of Elements ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#give-full-control-of-elements))

### Provide Callback Capabilities
플러그인이 이벤트에 의해 구동되는 경우 각 이벤트에 대해 콜백 기능을 제공하는 것이 좋습니다. 또한 사용자 지정 이벤트를 만든 다음 해당 이벤트에 대한 콜백을 제공 할 수 있습니다.
```javascript
var defaults = {
 
    // We define an empty anonymous function so that
    // we don't need to check its existence before calling it.
    onImageShow : function() {},
 
    // ... rest of settings ...
 
};
 
// Later on in the plugin:
 
nextButton.on( "click", showNextImage );
 
function showNextImage() {
 
    // Returns reference to the next image node
    var image = getNextImage();
 
    // Stuff to show the image here...
 
    // Here's the callback:
    settings.onImageShow.call( image );
}
```

사용자는 다음과 같이 callback 을 정의 할 수 있습니다.
```javascript
$( "ul.imgs li" ).superGallery({
    onImageShow: function() {
        $( this ).after( "<span>" + $( this ).attr( "longdesc" ) + "</span>" );
    },
 
    // ... other options ...
});
```

### Remember, It's a Compromise
* Flexibility:  
  How many situations will your plugin be able to deal with?
* Size:  
  Does the size of your plugin correspond to its level of functionality?  
  I.e. Would you use a very basic tooltip plugin if it was 20k in size? – Probably not!
* Performance:  
  Does your plugin heavily process the options in any way? Does this affect speed?  
  Is the overhead caused worth it for the end user?

---
Index of Make jQuery Plugin
* [[Finding evaluating plugins]]
* [[Basic plugin creation]]
* [[Advanced plugin concepts]]
* [[Writing Stateful plugins with widget factory]]