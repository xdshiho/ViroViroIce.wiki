# As coisa de lua da engine legal!!! :]
Por conveniencia:

[API da Psych original](https://shadowmario.github.io/psychengine.lua/)

[API da PsychWiki](https://github.com/MemeFlavor/PsychWiki/wiki/)

[Changelog da Psych Mint](https://github.com/inky03/PsychEngineMint/blob/mod/docs/CHANGELOG.md)

***

## Variáveis

* **`stageUI`**: Retorna o nome da UI atual. Retorna `normal` por padrão.
* **`mechanics`**: Retorna `true` ou `false` se a opção `Mechanics` estiver ativada ou não.
* **`modchart`**: Retorna `true` ou `false` se a opção `Modchart` estiver ativada ou não.
* **`pixelRender`**: Retorna `true` ou `false` se a opção `Week 6 Pixel Rendering` estiver ativada ou não.
* **`allowMiku`**: Retorna `true` ou `false` se a opção `no Miku D-sides` estiver ativada ou não.
* **`extra`**: Retorna `true` ou `false` se a opção `extra` estiver ativada ou não.

***

## Funções

### **makeLuaBox(tag:String, abas:Array\<String\>, abaPadrão:String, largura:Int, altura:Int, x:Float, y:Float)**

Cria uma caixa com as `abas` fornecidadas.

Exemplo:
```lua
makeLuaBox('funnyBox', {'Aba 1', 'Aba 2', 'Aba 3'}, 'Aba 2', 300, 280, 0, 0)
```

***

### **makeLuaButton(tag:String, nome:String, largura:Int, altura:Int, x:Float, y:Float)**

Cria um botão com o `nome` fornecido. Chama [onButtonPressed](url) quando pressionado.

Exemplo:
```lua
makeLuaButton('funnyButton', 'Botão', 100, 40, 0, 0)
```

***

### **makeLuaInputText(tag:String, textoPadrão:String, tamanho:Int, largura:Int, x:Float, y:Float)**

Cria uma caixa de texto, pode ter um `textoPadrão` se quiser.

Exemplo:
```lua
makeLuaInputText('funnyInputText', 'blah blah texto padrão', 8, 200, 0, 0)
```

***

### **makeLuaSlider(tag:String, nome:String, minimo:Float, máximo:Float, padrão:Float, largura:Int, x:Float, y:Float)**

Cria um slider com o `nome` e um valor `minimo` e `máximo` fornecido. Chama [onSliderChanged](url) quando o valor é mudado.

Exemplo:
```lua
makeLuaSlider('funnySlider', 'Slider', 0, 1, 0.5, 200, 0, 0)
```

***

### **makeLuaCheckBox(tag:String, nome:String, padrão:Bool, hitbox:Int, x:Float, y:Float)**

Cria uma check box com o `nome` fornecido. Retorna `false` por padrão.

Exemplo:
```lua
makeLuaCheckBox('funnyCheckBox', 'Check Box', true, 100, 0, 0)
```