# Mily's Modcharting Backend FR???!

(tudo está sendo testado em um modfolder contendo apenas a Endless (D-sides). Futuramente uma Wiki com um doc mais bem explicado irá aparecer aqui!)

ah e os exemplos em Hscript é puramente enfeite pq ainda nn testei lol

todos os modcharts são arquivos ou em `.lua`, ou (provavelmente) `.hx` que irão ser colocados como scripts normais.

***

### addModchart(modchart:String):Void
Adiciona os modcharts que pretende usar nas músicas. Elas não são ativas desde o começo, sendo apenas colocadas.

exemplos: `drunk`, `invert`, `beat`, `flip`, `zigzag`, etc.

* Lua Script
```lua

function onCreatePost()
     addModchart('drunk');
     addModchart('beat');
     addModchart('zigzag');
end
```
* Hscript
```haxe

function onCreatePost():Void {
    game.addModchart('drunk');
    game.addModchart('beat');
    game.addModchart('zigzag');
}
```

***

### easeModchart(modchart:String, intensity:Dynamic, duration:Float, ?ease:String = 'linear'):String
Faz um tween de um modchart na música.

* Lua Script
```lua
function onStepHit()
     if curStep == 128 then
          easeModchart('drunk', 1.5, 4, 'linear');
     end
end
```
* Hscript
```haxe
function onStepHit():Void {
    if (curStep == 128) {
        game.easeModchart('drunk', 1.5, 4, 'linear');
    }
}
```

***

### setModchart(modchart:String, value:Dynamic):Void
Seta o valor de um modchart.

* Lua Script
```lua
function onStepHit()
     if curStep == 64 then
          setModchart('drunk', 1.5, 4);
     end
end
```
* Hscript
```haxe
function onStepHit():Void {
    if (curStep == 64) {
        game.setModchart('drunk', 1.5, 4);
    }
}
```

***

### clearModchart(modchart:String):Void

Remove um modchart.

* Lua Script
```lua
local ron = true
function onCreatePost(elapsed)
     if ron then
          clearModchart('zigzag');
     else
     end
end
```

* Hscript
```haxe
var ron:Bool = true;

function onCreatePost() {
    if (ron) {
        game.clearModchart("zigzag");
    } else {
          //eu vou parar de oclocar hx por agora, nem sei se funciona e nn quero passar info desinformação oof
    }
}
```

