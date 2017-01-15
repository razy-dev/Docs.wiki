Index of Make jQuery Plugin
* [[Finding evaluating plugins]]
* [[Basic plugin creation]]
* [[Advanced plugin concepts]]
* [[Stateful plugins with widget factory]]

---
## Basic plugin creation ([원문보기](http://learn.jquery.com/plugins/basic-plugin-creation/))
### Basic Plugin Authoring

    (function ( $ ) {  // Protecting the $ Alias and Adding Scope

        $.fn.greenify = function() {      // create new funciton
            this.css( "color", "green" ); // do something
            return this;                  // return original jQuery object Chaining
        };
         
    }( jQuery ));     // Protecting the $ Alias and Adding Scope

    $( "a" ).greenify(); // usage plugin. Makes all the links green.
  
  
### Using the each() Method
전형적인 jQuery 객체는 모든 DOM 요소에 대한 참조를 포함하므로 jQuery 객체를 종종 컬렉션이라고합니다.  
특정 요소를 조작하려는 경우 (예 : 데이터 속성 가져 오기, 특정 위치 계산) .each ()를 사용하여 요소를 반복해야합니다. 

    (function ( $ ) {
        $.fn.myNewPlugin = function() {
            return this.each(function() {
                $(this).append( .... );
            });
        };
    }( jQuery ));


### Accepting Options
플러그인을 사용 할 때 옵션이용하여 플러그인을 사용자 정의 할 수있게 만드는 것이 좋습니다.  
이렇게하는 가장 쉬운 방법(특히 많은 옵션이있는 경우) 객체 리터럴 형식의 옵션을 사용하는 것입니다.

* **기본값을 plugin 내부에서 직접 지정하는 방법**

        (function ( $ ) {
         
            $.fn.greenify = function( options ) {
         
                // This is the easiest way to have default options.
                var settings = $.extend({
                    // These are the defaults.
                    color: "#556b2f",
                    backgroundColor: "white"
                }, options );
         
                // Greenify the collection based on the settings variable.
                return this.css({
                    color: settings.color,
                    backgroundColor: settings.backgroundColor
                });
         
            };
         
        }( jQuery ));

        $( "a" ).greenify( { color: "RED" } ); // usage plugin. Makes all the links read.

  
* **기본값을 plugin 내부 변수로 정의 하는 방법** (역자추가)

        ...
            $.fn.greenify = function( options ) {
                var settings = $.extend( defaults, options );

                var defaults = {
                    color: "#556b2f",
                    backgroundColor: "white"
                }
        ...

        $( "a" ).greenify( { color: "RED" } ); // usage plugin. Makes all the links read.

  
* **기본값을 plugin 외부 변수로 정의 하는 방법** (역자추가)  
기본값을 plugin 외부 변수로 정의 할 경우 plugin 사용 전에 기본값을 임의로 변경하여 적용 할 수 있습니다.

        ...
            $.fn.greenify = function( options ) {
                var settings = $.extend( defaults, options );
                ...
            });

            $.fn.greenify.defaults= {
                color: "#556b2f",
                backgroundColor: "white"
            }
        ...

        $.fn.greenify.defaults.color = "RED";
        $( "a" ).greenify(); // usage plugin. Makes all the links read.

  
### Putting It Together  
* **기본 샘플 코드**

        (function( $ ) {
         
            $.fn.showLinkLocation = function() {
         
                this.filter( "a" ).each(function() {
                    var link = $( this );
                    link.append( " (" + link.attr( "href" ) + ")" );
                });
         
                return this;
         
            };
         
        }( jQuery ));
         
        // Usage example:
        $( "a" ).showLinkLocation();

* **최적화된 코드**

        (function( $ ) {
         
            $.fn.showLinkLocation = function() {
         
                this.filter( "a" ).append(function() {
                    return " (" + this.href + ")";
                });
         
                return this;
         
            };
         
        }( jQuery ));


---

Index of Make jQuery Plugin
* [[Finding evaluating plugins]]
* [[Basic plugin creation]]
* [[Advanced plugin concepts]]
* [[Stateful plugins with widget factory]]
