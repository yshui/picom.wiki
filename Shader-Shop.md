This page lists window shaders created by users of picom. You can put your own shaders here.

## Grayscale filter

**Author:** [@yshui](https://github.com/yshui)

**Description:** This shader turns all of your windows black-and-white.

**Screenshot:**

<img src="images/shader_grayscale.png" width=600/>

```glsl
uniform sampler2D tex;
uniform float opacity;
void main() {
    vec4 color = texture2D(tex, gl_TexCoord[0].xy);
    gl_FragColor = vec4(
        vec3(0.2126 * color.r + 0.7152 * color.g + 0.0722 * color.b) * opacity,
        color.a * opacity);
}
```