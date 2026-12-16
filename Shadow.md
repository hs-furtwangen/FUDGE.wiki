FUDGE uses a technique called *shadow mapping* to render real-time shadows. 

## Shadow Mapping

The scene is first rendered from the perspective of a light, storing the depth of the closest surfaces in a texture called a *shadow map*. When rendering the scene from the camera's perspective, each fragment's depth relative to the light is compared to the stored depth. If it lies behind another surface, it is in shadow.

<img width="1440" height="714" alt="ShadowMapping" src="https://github.com/user-attachments/assets/5df112c8-4d89-42eb-a347-0b3446403c2b" />

## Artifacts and Bias

Due to the limited resolution and precision of the shadow map, surfaces may incorrectly cast shadows onto themselves. This results in dark spots or stripes known as *shadow acne*. Two types of bias help reduce this effect.

- **Depth Bias** adds a small offset to the depth comparison. Too large a bias causes shadows to detach from their casting objects, an effect known as *peter-panning*.
- **Normal Bias** offsets the position used to sample the shadow map along the surface normal. This is particularly useful for surfaces illuminated at shallow angles. Excessive values may cause shadows to shrink or light to leak through geometry.

Both biases should be kept as small as possible while avoiding visible artifacts.

## Shadow Pancaking

For directional lights, reducing the depth range of the shadow map improves depth precision and helps prevent shadow acne. To preserve shadows cast by objects beyond the light's near plane, their vertices are clamped to that plane, effectively flattening them like a pancake. This can distort large triangles intersecting the near plane. Moving the near plane back reduces these artifacts at the expense of depth precision.