VNX (Visual Novel XML) Files are XML files that are used internally to power Director VN Engine. It uses .vnx extension. It follows all XML rules.

```xml
<Script>
    <Label name="main">
        <Load>Audio/Music/Yawn</Load>
        <Load type="sprite">Img/Char/moon</Load>

        <Element-Create name="bg" path="Img/Bg/classroom1" x="960" y="540" _h="h"/>
        <JS>log("hello world")</JS>
        <Element-Create name="char" path="Img/Char/moon" x="960" y="1200" r="0" o="2" _h="h"/>
        <Music-Play>Audio/Music/Yawn</Music-Play>
        <Text>hello world</Text>
        <Jump label="test"/>
    </Label>
    <Label name="test">
        <Element-Destroy name="char"/>
        <Text>Jump test here</Text>
    </Label>
</Script>
```
This is an example of .vnx script file.

# Tags
## \<Script>
The base VNX tag. All VNX files must start and end with \<Script> and \</Script> respectively. Script tags can only contain \<Label> tags.
## \<Label>
Label tags define a section of your visual novel. They're contained in <Script> tags, and are used for separating and flow control of VN.

Attributes:
* (required) name: the name of the label. This is used for flow control.

## \<Text>
Text tags are simple dialogues. Everything between a \<Text> tag will be displayed inside the dialogue box.
