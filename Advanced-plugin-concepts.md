Index of Make jQuery Plugin
* [[Finding evaluating plugins]]
* [[Basic plugin creation]]
* [[Advanced plugin concepts]]
* [[Stateful plugins with widget factory]]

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

### Bob and Sue ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#bob-and-sue))
### Do You See The Problem? ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#do-you-see-the-problem))
### A Better Model ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#a-better-model))
### Don't Create Plugin-specific Syntax ([원문보기](https://learn.jquery.com/plugins/advanced-plugin-concepts/#don-39-t-create-plugin-specific-syntax))

### Give Full Control of Elements
### Provide Callback Capabilities
### Remember, It's a Compromise

---
Index of Make jQuery Plugin
* [[Finding evaluating plugins]]
* [[Basic plugin creation]]
* [[Advanced plugin concepts]]
* [[Stateful plugins with widget factory]]