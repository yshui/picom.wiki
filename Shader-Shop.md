This page lists window shaders created by users of picom. You can put your own shaders here.

For information on how to use these shaders, please consult the `--glx-fshader-win` option in the man page. Note currently this feature is not implemented in the experimental backends yet.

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

## Colorscheme filter

**Author:** [@KiranWells](https://github.com/KiranWells)

**Description:** This shader restricts all windows to a certain colorscheme, by default Nord.

**Screenshot:**

[![shader-nord.jpg](https://i.postimg.cc/7ZB2dtXq/shader-nord.jpg)](https://postimg.cc/WdkzJnQy)

```glsl
// The Nord colorscheme is used by default, 
// but you can make your own by changing `colors`

uniform float opacity;
uniform float time;
uniform bool invert_color;
uniform sampler2D tex;

float sin_rand() {
  return sin(gl_FragCoord.x + cos(gl_FragCoord.y));
}

float random(float seedChange) {
  vec2 seed = gl_FragCoord.xy + sin(seedChange);
  return fract(dot(vec2(sin(mod(seed.x / cos(seed.y), 5.0) * 10000.0)), vec2(1.1, 12.2)));
}

void main() {
  vec4 c = texture2D(tex, gl_TexCoord[0].xy);
  vec4 d = c;
  vec3 colors[16];
    colors[0 ] = vec3(0.18 ,0.204,0.251);
    colors[1 ] = vec3(0.231,0.259,0.322);
    colors[2 ] = vec3(0.263,0.298,0.369);
    colors[3 ] = vec3(0.298,0.337,0.416);
    colors[4 ] = vec3(0.847,0.871,0.914);
    colors[5 ] = vec3(0.898,0.914,0.941);
    colors[6 ] = vec3(0.925,0.937,0.957);
    colors[7 ] = vec3(0.561,0.737,0.733);
    colors[8 ] = vec3(0.533,0.753,0.816);
    colors[9 ] = vec3(0.506,0.631,0.757);
    colors[10] = vec3(0.369,0.506,0.675);
    colors[11] = vec3(0.749,0.38 ,0.416);
    colors[12] = vec3(0.816,0.529,0.439);
    colors[13] = vec3(0.922,0.796,0.545);
    colors[14] = vec3(0.639,0.745,0.549);
    colors[15] = vec3(0.706,0.557,0.678);
 
  float mindist = 100.0;
  int minind = 0;
  float mindist2 = 100.0;
  int minind2 = 0;
  for (int i = 0; i < 16; i++) {
    float dist = length(c.xyz - colors[i]);
    if (dist < mindist) {
      mindist2 = mindist;
      mindist = dist;
      minind2 = minind;
      minind = i;
    }
  }
  float ratio = mindist / (mindist + mindist2);
  float r = random(1.0) * 0.4 + 0.25;
  if (r > ratio)
    c.xyz = colors[minind];
  else 
    c.xyz = colors[minind2];

  c.xyz = mix(mix(colors[minind], colors[minind2], ratio), c.xyz, 0.5);
  
  if (invert_color)
    c = vec4(vec3(c.a, c.a, c.a) - vec3(c), c.a);
  c *= opacity;
  gl_FragColor = vec4(c);
}
```

## Swizzle rainbow

**Author:** [@FranchuFranchu](https://github.com/FranchuFranchu)

**Description:** This shader slowly "swizzles" the colors of your windows. Swizzling means, for example, changing all the green colors to red, all the red colors to blue, and all the blue colors to green. The result is the colors of your screen changing like a rainbow.

**Screenshot:** 

[![screenshot.png](https://i.postimg.cc/bN7rQQ8H/screenshot.png)](https://postimg.cc/LnVmSgJn)

```glsl
#version 130
#extension GL_ARB_shading_language_420pack: enable

#define CYCLE 5000 // The amount of miliseconds it takes to do a full "loop" around all the colors.

uniform float opacity;
uniform bool invert_color;
uniform sampler2D tex;
uniform float time;

float get_decimal_part(float f) {
	return f - int(f);
}

float snap0(float f) {
	return (f < 0) ? 0 : f;
}

void main() {
	vec4 c = texture2D(tex, gl_TexCoord[0].xy);
	float f = get_decimal_part(time / CYCLE);

	gl_FragColor.a = 1;

	float p[3] = {
		snap0(0.33 - abs(f - 0.33)) * 4,
		snap0(0.33 - abs(f - 0.66)) * 4,
		snap0(0.33 - abs(f - 1.00)) * 4 + snap0(0.33 - abs(f - 0.0)) * 4
	};
	gl_FragColor.r = p[0] * c.r + p[1] * c.g + p[2] * c.b;
	gl_FragColor.g = p[2] * c.r + p[0] * c.g + p[1] * c.b;
	gl_FragColor.b = p[1] * c.r + p[2] * c.g + p[0] * c.b;
}
```


## Color-preserving Invert

**Author:** [@KiranWells](https://github.com/KiranWells)

**Description:** This shader preserves the colors of an image when inverting the value. It allows the invert flag to be used without causing an unsightly neon mess. This helps preserve the look of pictures and things while keeping the high contrast look. ***Note: this shader has no effect unless the*** `invert_color` ***flag is set to true. To permanently enable it, replace the if statement to always be true.***

**Screenshot:** 

[![invert-shader.jpg](https://i.postimg.cc/02jxZt6Y/invert-shader.jpg)](https://postimg.cc/14kL3rrX)

```glsl
// Changes the behavior of inverting color to preserve the hue
// In other words, the invert flag will now only invert the 
// lightness value. This helps preserve the look of pictures and
// things while keeping the high contrast look.

uniform float opacity;
uniform bool invert_color;
uniform sampler2D tex;

#define pi 3.14159265358979323846264

// adapted from https://stackoverflow.com/questions/9234724/how-to-change-hue-of-a-texture-with-glsl
vec3 hue_rotate(in vec3 c, in float hueAdjust) {
  const vec4  kRGBToYPrime = vec4 (0.299, 0.587, 0.114, 0.0);
  const vec4  kRGBToI     = vec4 (0.596, -0.275, -0.321, 0.0);
  const vec4  kRGBToQ     = vec4 (0.212, -0.523, 0.311, 0.0);

  const vec4  kYIQToR   = vec4 (1.0, 0.956, 0.621, 0.0);
  const vec4  kYIQToG   = vec4 (1.0, -0.272, -0.647, 0.0);
  const vec4  kYIQToB   = vec4 (1.0, -1.107, 1.704, 0.0);

  vec4    color   = vec4(c, 1.0);

  // Convert to YIQ
  float   YPrime  = dot (color, kRGBToYPrime);
  float   I      = dot (color, kRGBToI);
  float   Q      = dot (color, kRGBToQ);

  // Calculate the hue and chroma
  float   hue     = atan (Q, I);
  float   chroma  = sqrt (I * I + Q * Q);

  // Make the adjustments
  hue += hueAdjust * 2. * pi;

  // Convert back to YIQ
  Q = chroma * sin (hue);
  I = chroma * cos (hue);

  // Convert back to RGB
  vec4    yIQ   = vec4 (YPrime, I, Q, 0.0);
  color.r = dot (yIQ, kYIQToR);
  color.g = dot (yIQ, kYIQToG);
  color.b = dot (yIQ, kYIQToB);

  return color.rgb;
}

void main() {
	vec4 c = texture2D(tex, gl_TexCoord[0].xy);
	
	if (invert_color) {
		c.xyz = 1.0 - c.xyz;
		c.xyz = hue_rotate(c.xyz, 0.5);
	}
	c *= opacity;
  gl_FragColor = vec4(c);
}
```

## Fullscreen antialiasing (subpixel filtering support)

**Author:** [@nick87720z](https://github.com/nick87720z)

**Description:** This shader allowes to get fullscreen subpixel or greyscale antialiasing in X11 window system with XRandr assistance. Written in honor of expiration of patents, covering subpixel graphics layout. This can make LCD display look like CRT / analogue display.

Principle:
 - XRandr sets virtual display resolutions 3x higher than physical (for popular rgb layouts, supported by freetype).
 - Picom applies shader, which filters content so, that Xrandr can just pick pixels using nearest-neighbor scaling mode.

***Be advised:*** *it's very power hungry, which can overheat system, turn PC into toster, scramble cocroaches... (you were warned).*

<details>
  <summary>Code: downscale-filter.glsl</summary>

```glsl
#version 330
/**
 * This shader allowes to get fullscreen subpixel or greyscale antialiasing in X11 window system with XRandr assistance.
 * Be advised - it's very power hungry, so good graphics card is necessary for relatively smooth experience (perhaps gaming card).
 *
 * Written while celebrating the expiration of patents, covering subpixel graphics layout.
 * Subpixel FSAA makes it look like CRT analogue display display.
 *
 * Principle:
 * - XRandr sets virtual display resolutions 3x higher than physical (for popular rgb layouts, supported by freetype).
 * - Picom applies shader, which filters content so, that Xrandr can just pick pixels using nearest-neighbor scaling mode.
 *
 * Configuration notes:
 * - font subpixel rendering is of no use - will be unnoticeable, also this shader has own subpixel filter.
 * - disable both compositing and its effects until you test performance.
 * - There are multiple filters available.
 * - Functions, implementing separated stages, mention stage number in function name. Need to be moved to separate files for proper use.
 *
 * WARNING:
 * This shader is meaned to be applied to screen instead of windows.
 * - Lack of this support makes problem using 'wx_3fold', which skips pixels, discarded on downscale, thus increasing performance.
 * - Less effective when applied to windows instead of screen.
 * Also multiple stages may be still not supported.
 *
 * Example ~/.xprofile:
 * ############################
 *		export GDK_SCALE=3
 *		export GDK_DPI_SCALE=0.33333
 *		export ELM_SCALE=3
 *		export QT_AUTO_SCREEN_SCALE_FACTOR=0
 *		export QT_SCREEN_SCALE_FACTORS=3
 *
 *      # Size needs to be configured early, before desktop loading, or it could behave incorrectly.
 *		xrandr --output LVDS1 --scale 1x1 --filter nearest 
 *		xrandr --output LVDS1 --scale 3x3 --filter nearest
 * ############################
 *
 * Scaled icon theme is recommended.
 * Be advised, mouse pointer is not processed by picom.
 */

uniform vec2 texcoord;
uniform sampler2D tex;

//vec4 default_post_processing(vec4 c);

/******* Configuration ************/

#define wx_3fold 0
// Flag to skip positions to be ignored by following nearest filter.
// Only for 3-fold window position (or it could be applied to pre-xrandr screen composition).

// Filter function choice:

//#define FUNC 0  // subpixel + 3x3 averaging
#define FUNC 1   // 3x3 averaging
//#define FUNC 2  // adjusted bilinear 5x5
//#define FUNC 3  // cosine filter

// Filter stage choice (0 - single pass version):

#define STAGE 0
//#define STAGE 1
//#define STAGE 2

// Subpixel order choice

#define RGB 1
//#define BGR 1

/**********************************/

#if wx_3fold
	const vec4 skip_color = vec4(0.0, 0.0, 0.0, 1.0); // Uncomment when used
#endif

/******************** Subpixel: horizontal RGB format ************************/
#if FUNC == 0

/**************************** One-pass variant *****************************/
#if STAGE == 0

vec4 window_shader()
{
#if wx_3fold
	// Horizontal position first.
	// For usual horizontal screen orientation this means more points will not need second check for skip.
	if (int( texcoord.x) % 3 != 1)
		return skip_color;
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	vec4 accum = vec4(0);
	vec4 c[5];

	ivec2 tex_size = textureSize( tex, 0);
	float x = 0,
	      y = texcoord.y - 4.0 / 6;
	vec2 p;
	for (int i=0; i<2; i++, y += 1.0/3 + 1)
	{
		p.y = y / tex_size.y;
		x = texcoord.x - 2;
	#define fetch_tex(j)           \
			p.x = x / tex_size.x;   \
			c[j] = texture( tex, p); \
			x += 1
		fetch_tex(0);
		fetch_tex(1);
		fetch_tex(2);
		fetch_tex(3);
		fetch_tex(4);
	#undef fetch_tex

	#if RGB == 1
		c[3].r = c[2].r;
		c[2].r = c[1].r;
		c[1].r = c[0].r;
		c[1].b = c[2].b;
		c[2].b = c[3].b;
		c[3].b = c[4].b;
	#elif BGR == 1
		c[3].b = c[2].b;
		c[2].b = c[1].b;
		c[1].b = c[0].b;
		c[1].r = c[2].r;
		c[2].r = c[3].r;
		c[3].r = c[4].r;
	#endif

		accum += (c[1] + c[2] + c[3]);
	}
	return accum / 6;
}
#endif

/***************************** Stage-1 *****************************/
#if STAGE == 1

vec4 window_shader()
{
#if wx_3fold
	// Horizontal position first.
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	float x = texcoord.x / tex_size.x;
	return (texture( tex, vec2( x, (texcoord.y - 4.0/6) / tex_size.y)) +
	        texture( tex, vec2( x, (texcoord.y + 4.0/6) / tex_size.y)) ) / 2;
}
#endif

/***************************** Stage-2 *****************************/
#if STAGE == 2

vec4 window_shader()
{
	int x = int( texcoord.x);
#if wx_3fold
	if (int( texcoord.x) % 3 != 1)
		return skip_color;
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 p = ivec2( int( texcoord.x)-2, texcoord.y);
	vec4 c[5];
	c[0] = texelFetch( tex, p, 0); p.x++;
	c[1] = texelFetch( tex, p, 0); p.x++;
	c[2] = texelFetch( tex, p, 0); p.x++;
	c[3] = texelFetch( tex, p, 0); p.x++;
	c[4] = texelFetch( tex, p, 0);

	#if RGB == 1
		c[3].r = c[2].r;
		c[2].r = c[1].r;
		c[1].r = c[0].r;
		c[1].b = c[2].b;
		c[2].b = c[3].b;
		c[3].b = c[4].b;
	#elif BGR == 1
		c[3].b = c[2].b;
		c[2].b = c[1].b;
		c[1].b = c[0].b;
		c[1].r = c[2].r;
		c[2].r = c[3].r;
		c[3].r = c[4].r;
	#endif
	return (c[1] + c[2] + c[3]) / 3;
}
#endif
#endif

/***************************** Greyscale: 3x3 box *****************************/
#if FUNC == 1

vec4 window_shader()
{
#if wx_3fold
	if (int( texcoord.x) % 3 != 1)
		return skip_color;
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	return (texture( tex, vec2( (texcoord.x - 4.0/6) / tex_size.x, (texcoord.y - 4.0/6) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x - 4.0/6) / tex_size.x, (texcoord.y + 4.0/6) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x + 4.0/6) / tex_size.x, (texcoord.y - 4.0/6) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x + 4.0/6) / tex_size.x, (texcoord.y + 4.0/6) / tex_size.y)) ) / 4;
}
#endif

/************************ Greyscale: 5x5 (bi)linear **************************/
#if FUNC == 2

/***************************** One-pass variant *****************************/
#if STAGE == 0

vec4 window_shader()
{
#if wx_3fold
	if (int( texcoord.x) % 3 != 1)
		return skip_color;
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	return (texture( tex, vec2( (texcoord.x - 4.0/3) / tex_size.x, (texcoord.y - 4.0/3) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x        ) / tex_size.x, (texcoord.y - 4.0/3) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x + 4.0/3) / tex_size.x, (texcoord.y - 4.0/3) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x - 4.0/3) / tex_size.x, (texcoord.y        ) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x        ) / tex_size.x, (texcoord.y        ) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x + 4.0/3) / tex_size.x, (texcoord.y        ) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x - 4.0/3) / tex_size.x, (texcoord.y + 4.0/3) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x        ) / tex_size.x, (texcoord.y + 4.0/3) / tex_size.y)) +
	        texture( tex, vec2( (texcoord.x + 4.0/3) / tex_size.x, (texcoord.y + 4.0/3) / tex_size.y)) ) / 9;
}

/***************************** Stage-1 *****************************/
#elif STAGE == 1

vec4 window_shader()
{
#if wx_3fold
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	float x = texcoord.x / tex_size.x;
	return (texture( tex, vec2( x, (texcoord.y - 4.0/3) / tex_size.y)) +
	        texture( tex, vec2( x, (texcoord.y        ) / tex_size.y)) +
	        texture( tex, vec2( x, (texcoord.y + 4.0/3) / tex_size.y)) ) / 3;
}

/***************************** Stage-2 *****************************/
#elif STAGE == 2

vec4 window_shader()
{
#if wx_3fold
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	float y = texcoord.y / tex_size.y;
	return (texture( tex, vec2( (texcoord.x - 4.0/3) / tex_size.x, y)) +
	        texture( tex, vec2( (texcoord.x        ) / tex_size.x, y)) +
	        texture( tex, vec2( (texcoord.x + 4.0/3) / tex_size.x, y)) ) / 3;
}

#endif
#endif

/***************************** Greyscale: 7x7 sine wave interpolation *****************************/
// Single wave fragment spans from one pixel center right to neighbor.
// Same is about its kernel.
// function: (cos(x*pi)+1)/2
// Kernel, from center to edge (one half):
// [c1..c4] =
// [(π + 7 × sin(π ÷ 7)) ÷ (7π),
//	(2π + 7(sin((3 ÷ 7) × π) − sin(π ÷ 7))) ÷ (14π),
//	(2π + 7(sin((2 ÷ 7) × π) − sin((3 ÷ 7) × π))) ÷ (14π),
//	(2π − 7 × sin((2 ÷ 7) × π)) ÷ (14π)] =
// = [0.2809666265, 0.2289669974, 0.1121248916, 0.01842479776]
//
// Kawase sampling distribution per dimension:
// 0*0 0*1*0 0*0 
// ratios:      (c2 / c1 * 2), -(c3 / c4) = 1.629851917, −6.085542595
// multipliers: (c1 / 2 + c2), (c3 + c4)  = 0.3694503107, 0.1305496893
// distance:    (c2/c1*2) / (c2/c1*2+1)-0.5  = 0.5 + 0.1197504531
//              -(c3/c4) /-(c3 / c4 + 1)-1/2 = 2.5 - 0.3588675480

/***************************** One-pass variant *****************************/
#if FUNC == 3

#if STAGE == 0

vec4 window_shader()
{
#if wx_3fold
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	float x[4] = float[]((texcoord.x - 0.6197504531) / tex_size.x, (texcoord.x + 0.6197504531) / tex_size.x,
	                     (texcoord.x - 2.141132452)  / tex_size.x, (texcoord.x + 2.141132452)  / tex_size.x);
	float y[4] = float[]((texcoord.y - 0.6197504531) / tex_size.y, (texcoord.y + 0.6197504531) / tex_size.y,
	                     (texcoord.y - 2.141132452)  / tex_size.y, (texcoord.y + 2.141132452)  / tex_size.y);
	vec4 col;
	col =  (texture( tex, vec2( x[2], y[2])) +
	        texture( tex, vec2( x[2], y[3])) +
	        texture( tex, vec2( x[3], y[2])) +
	        texture( tex, vec2( x[3], y[3])) ) * 0.01704322138;
	col += (texture( tex, vec2( x[0], y[2])) +
	        texture( tex, vec2( x[0], y[3])) +
	        texture( tex, vec2( x[1], y[2])) +
	        texture( tex, vec2( x[1], y[3])) +
	        texture( tex, vec2( x[2], y[0])) +
	        texture( tex, vec2( x[2], y[1])) +
	        texture( tex, vec2( x[3], y[0])) +
	        texture( tex, vec2( x[3], y[1])) ) * 0.04823162328;
	col += (texture( tex, vec2( x[0], y[0])) +
	        texture( tex, vec2( x[0], y[1])) +
	        texture( tex, vec2( x[1], y[0])) +
	        texture( tex, vec2( x[1], y[1])) ) * 0.1364935321;
	return col;
}

/***************************** Stage-1 *****************************/

#elif STAGE == 1

vec4 window_shader()
{
#if wx_3fold
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	float y = texcoord.y / tex_size.y;
	return (texture( tex, vec2( (texcoord.x - 0.6197504531) / tex_size.x, y)) +
	        texture( tex, vec2( (texcoord.x + 0.6197504531) / tex_size.x, y)) ) * 0.3694503107 +
	       (texture( tex, vec2( (texcoord.x - 2.141132452 ) / tex_size.x, y)) +
	        texture( tex, vec2( (texcoord.x + 2.141132452 ) / tex_size.x, y)) ) * 0.1305496893;
}

/***************************** Stage-2 *****************************/
#elif STAGE == 2

vec4 window_shader()
{
#if wx_3fold
	if (int( texcoord.x) % 3 != 1)
		return skip_color;
	if (int( texcoord.y) % 3 != 1)
		return skip_color;
#endif
	ivec2 tex_size = textureSize( tex, 0);
	float x = texcoord.x / tex_size.x;
	return (texture( tex, vec2( x, (texcoord.y - 0.6197504531) / tex_size.y)) +
	        texture( tex, vec2( x, (texcoord.y + 0.6197504531) / tex_size.y)) ) * 0.3694503107 +
	       (texture( tex, vec2( x, (texcoord.y - 2.141132452 ) / tex_size.y)) +
	        texture( tex, vec2( x, (texcoord.y + 2.141132452 ) / tex_size.y)) ) * 0.1305496893;
}

#endif
#endif
```

</details>