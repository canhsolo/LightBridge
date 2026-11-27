# LightBridge — effects-only development

## Goal
A macOS photographic finishing application derived from FrameMatter. Preserve an already graded JPEG/TIFF when film color is at 0%, while allowing the existing film gate, border, date, dust, scratches, aging and leaks and independent grain and halation.

## Status
- The per-image `filmColorOpacity` value is persisted in Sidecar with a backward-compatible default of 1. A unit test covers round-trip and normalization. The setting is not yet connected to rendering or UI; the existing no-film option is unchanged.
- Existing JPEG/TIFF/PNG/HEIC decoding is available in ImageDecoder.
- No native build or test run has been performed for these changes.

## Implementation order
1. Inspect the engine's overscan geometry, film alpha, factory markings and output scan stages. Factor shared gate/artifact composition out of spectral development, retaining the existing seed, scale, orientation, and controls. Do not simply remove the Swift noFilm guards: that would apply incompatible geometry to the original image.
2. Introduce an explicitly color-managed source branch for rendered RGB, with source ICC conversion to a shared working space. For neutral adjustments and zero opacity, preserve the source appearance inside the gate (except where enabled effects intentionally modify it). Avoid applying scene exposure solve, spectral film/paper transforms, or an extra tone curve to that branch.
3. Align the spectral and source branches to the same gate geometry. Blend film color/tonal response in a common documented working space, with exact endpoint bypasses. Add independently applied artifact stages so opacity never fades the border or effects. Grain and halation currently operate on film density/exposure; implement independent RGB-domain effects, or a validated transfer of their residuals, rather than promising exact equivalence to spectral modeling.
4. Wire the same render path into preview, detail, thumbnails and export, including crop/rotate and cache invalidation. Then expose Film Color opacity and Effects Only in SwiftUI. Preserve the original film mode and defaults.
5. Test 0%, 50%, 100%, no effects, each effect alone at 0%, gate/date/sprockets, deterministic artifacts, cropped and rotated images, tagged sRGB/P3 and 16-bit TIFF, and full-resolution exports. Verify preview/export matching and preservation of original ICC where supported by the selected output recipe. Compare the unmodified 100% default against upstream.
6. Build with the upstream macOS/Metal toolchain. Verify local sidecar and application identity isolation before installing alongside FrameMatter. Retain upstream notices and verify third-party asset permissions before any distribution.

## Scope
Single-image finishing first; half-frame pairs, digital intermediate and external CLI/MCP integration should retain existing behavior until separately supported. Main remains unchanged until build and visual acceptance.
