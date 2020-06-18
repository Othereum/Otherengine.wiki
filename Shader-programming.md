There's some default parameters for GLSL shader:

## Vertex shader

```glsl
uniform mat4 uWorldTransform;
uniform mat4 uViewProj;

layout(location=0) in vec3 inPosition;
layout(location=1) in vec3 inNormal; // normalized
layout(location=2) in vec2 inTexCoord;
```

## Fragment shader

```glsl
#define MAX_LIGHTS 4

struct DirLight
{
    vec3 dir; // normalized
    vec3 color;
};

struct PointLight
{
    vec3 color;
    vec3 pos;
    float radius;
};

struct SpotLight
{
    vec3 color;
    vec3 pos;
    vec3 dir; // normalized
    float angle;
    float radius;
};

uniform sampler2D uTexture;
uniform float uSpecular;
uniform vec3 uCamPos;
uniform vec3 uSkyLight;
uniform DirLight uDirLight;
uniform PointLight uPointLights[MAX_LIGHTS];
uniform SpotLight uSpotLights[MAX_LIGHTS];
uniform int uNumPointLights; // never exceed MAX_LIGHTS
uniform int uNumSpotLights; // never exceed MAX_LIGHTS
```
