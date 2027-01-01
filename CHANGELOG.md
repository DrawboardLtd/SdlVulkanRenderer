# Changelog

Release notes for SdlVulkan.Renderer, one entry per `Major.Minor`, newest first.

The version NUMBER is not here: it lives in `src/Directory.Build.props` (`VersionMajorMinor`), and the
build job reads that property back rather than restating it, so a package can never declare a version
this file disagrees with. Bump it there and add the entry here, in the same commit.

**7.6 and later are THIS repo's releases, and do not line up with the upstream repo's numbers.** The
two version lines diverged at 7.6 — upstream's 7.6 is a lockstep DIR.Lib rebuild, this one's is the
descriptor-pool chaining below — and they have run independently since, so the same `Major.Minor` names
a different release in each. 7.5 and earlier are the shared history from before the split. Do not read
an entry here against upstream's entry for the same number, and do not conclude from a version gap that
this repo is behind: it tracks DIR.Lib's number, upstream numbers its own way.

## 14.18

**A picture is read back into memory that the caller keeps.** (Upstream SdlVulkan.Renderer 9.10.) Additive, on the same DIR.Lib 14.17.

- **`VulkanContext.ReadbackOffscreenRgba(Span<byte>)`** makes no array. The one that returns an array made two of the picture's size for each picture
  (70 MB for an A4 page at 300 dpi) and makes one now.
- An offscreen picture, a thumbnail capture and the inspector's screenshot are copied out of the card's shared memory whole, and turned from BGRA to
  RGBA 16 bytes at a time. The last two read that memory a byte at a time, on the render thread.
- **All three buffers lie in memory that the processor reads through its cache**, where the device has such. On a desktop card they did not, and reading
  was most of the time: with it such a page takes 14 to 19 ms on a GTX 1070, 217 without and 228 before.
- On an ARM laptop such a page takes 8 ms instead of 20, and the frame that takes over a thumbnail of 1024 x 1024 begins in 1.2 ms instead of 4.2.

## 14.17

**On DIR.Lib 14.17: a window does not stand still while text with new characters comes in, and Chinese, Japanese and Korean are typed in the
field.** (Upstream SdlVulkan.Renderer 9.8 and 9.9.) Letters stored on disk are made anew once where SharpAstro.Fonts 3.11 is used.

**A window does not stand still while text with new characters comes in** (#256). `MeasureText` and `DrawText` made the glyph of every character they
met for the first time before they went on, 8 ms for a Chinese one. On an ARM laptop the frame in which pilot's chat page got an answer with 42 of
them took 370 ms, and 1 s with 100. Now the longest frame is 6 ms, and 12 (medians of five runs; at worst 110 and 33 ms, waiting for a free core).

- **Text is laid out at once, by sizes read off the outlines of its glyphs**, the same to the bit as the glyphs' own. The pixels are made on other
  threads, and a new character shows a frame or a few later, in its place, so nothing moves when it comes.
- **`VkRenderer.RasterizeGlyphsInBackground`** says which way it goes. It is on for a window and off for an off-screen target, where a picture is often
  taken of a single frame: what was measured before that frame began is in it, as before.
- **A host with a loop of its own draws again while `FontAtlasDirty` is true**, as it had to before, or a new character does not show. `SdlEventLoop`
  does that. A host that draws its window once and looks no further turns the property off. One that keeps a picture with text in it (a cached
  layer, a thumbnail) draws that again too until `FontAtlasDirty` is false, or it keeps a gap.
- An emoji is made at once in either case, and the `PreWarm` methods and the glyph batches do what they did.

**Chinese, Japanese and Korean are typed in the field, not in a box at the window's corner.** What an input method has typed and not yet
committed (`ni'hao`) shows in the field that has the keyboard, underlined, and its candidates open under it. An app that gives the view its
`Ui` needs nothing else: neither a handler nor a call.

- **SDL is told that the app draws the composition** (`SDL_HINT_IME_IMPLEMENTED_UI` = "composition", before `SDL_Init`). By its default the
  platform draws it, and on Windows SDL then sends no `SDL_EVENT_TEXT_EDITING` at all. So `OnTextEditing`, which came with upstream's 7.20, was never
  called there, and the composition stood in a box of the system's: at the window's top left, or at the caret in an app that called
  `SetTextInputArea`. The candidates stay the platform's own window.
- **The loop does the rest for a view with its `Ui`**: the composition goes into the focused field, and after each frame the platform is told
  where that field's caret was painted, in window coordinates. The place stays where the composition began while it is typed, so the candidates do
  not run along with every letter; they go under the clause that is converted where the input method names one, as the Japanese ones do. A caret the
  input method did not say (-1) is after what is typed.
- **On Windows a composition ends when another field takes the keyboard.** The input method knows nothing of the app's fields, so the next key
  typed all of it into the new one. `SdlVulkanWindow.ClearComposition` is that call, for an app that needs it itself. SDL ends a composition
  on Windows only: elsewhere the call does nothing, and the composition goes on in the field that has the keyboard now.
- `OnTextEditing` and `SetTextInputArea` are as they were. **An app that wired them by hand drops both when it takes this**, with `Ui` set:
  its own `SetTextInputArea` with the moving caret wins over the held place, since the loop says that place once, so the candidates would
  run along with every letter; and its handler would set the composition again, with SDL's -1 for a caret that was not said.
- **An app that pumps SDL's events itself** and draws no composition would show nothing while text is composed: it sets the hint to "none"
  before it creates its window, and keeps the system's box. A value that is already there stands, the environment's too.
- **The same for an app on `SdlEventLoop` that starts text input and handles only `OnTextInput`** (no `Ui`, no `OnTextEditing`): it had the
  system's box until now and would show nothing while text is composed. It sets `Ui`, or `OnTextEditing`, or the hint to "none".

## 14.11

**On DIR.Lib 14.11: labels keep their words, disabled controls can be read, and an emoji has no dark rim.** (Upstream SdlVulkan.Renderer 9.2 to 9.7.
What draws 3D meshes there is in 14.3 to 14.5 already.) Additive: a program that states nothing about its frames sees no change of them.

- **A glyph of the bitmap atlas is drawn in its ink to its last pixel, and a colour glyph in its own colours.** `tex.frag` guessed from each texel
  whether it was a colour's, and guessed wrong at the edge of an outline, which stayed white (a line of white under the tick on a button), and for
  what is white in a colour glyph, which took the ink. The font says which it is now (`RgbaGlyphBitmap.IsColored`), and the atlas is premultiplied.
  `BitmapGlyphInkTests` holds it.
- **A frame schedule**: a cause may say which rectangle it changed (`SdlWindowView.RequestRedraw(RectF32)`), and the loop narrows the frame to it when
  every cause has; what is driven by time is declared (`TimeDrivenInterval`, `SetTimeDrivenDueIn`, `DeclareTick`) and paced by what a frame costs. For
  a window with a loop of its own there is the pure `FrameSchedule`. README "Frame schedule" has the rules.
- **A narrowed frame clears its region** to the frame's clear colour before it is painted, as a full frame clears the whole image. It was painted over
  what was there, so on a transparent window old text stayed under the new.
- SharpAstro.Fonts 3.5 through DIR.Lib, and SharpAstro.Png 4.15. Under `ColorGlyphTint` a dark glyph is drawn brighter than before.

## 14.5

**A mesh coloured by corner may let what is behind it through, a mesh may mirror a picture of its surroundings, and a picture on a surface that runs away
from the viewer is sharp.** (Upstream SdlVulkan.Renderer 9.7.) All of it is added; what was there is drawn as before but for such pictures.

- **`DrawColoredMesh` takes a material for all of the mesh**, which the corners' are multiplied by, and may be drawn see-through as the other
  meshes are: a scan or a plot of stress can be lighter, tinted, marked or half there in one frame and not in the next, from the same corners. A
  corner has an opacity now, which runs to the next as its colour does. A solid has no use for it, as before.
- **`DrawMirrored`** adds to a mesh that has been drawn what it mirrors of a picture of its surroundings, a panorama that goes once round the z axis.
  Chrome and polished parts of a CAD model have hardly any other look; the mean of such a picture made them a flat grey. It is there where the mesh
  is seen and nowhere else, in a pane as well and not in a hole.
- **A picture on a mesh is filtered anisotropically**, by up to eight samples, on a device that offers it (`samplerAnisotropy`, which is turned on
  then). At a flat angle a text on a label was blurred along the lines it is written in.
- `VkMeshPipeline.Colored` and `VkMeshPipeline.Mirroring` are the pipelines of the two. `ByCorner` is the first of a solid, as it was.

## 14.4

**Up to four lamps light a mesh, highlights are where the viewer sees them from where they stand, and a picture may have something else than
itself beyond its edges.** (Upstream SdlVulkan.Renderer 9.5.) What is new is added, and two things that were there change: a highlight in a perspective, and what a caller of the
public `VkMeshPipeline` passes to its `Draw`, which is 32 floats as before, with those after the matrix laid out anew.

- **Several lamps** (`MeshLamp`, `MeshLight.FromLamps`): three that hang about the mesh and one that goes with the viewer, each in a colour of
  its own and with a highlight of its own. Their light is added up. There was one, white, so a model that a CAD program lights from several sides
  could only be drawn with the one that comes nearest to them. A lamp may have another one opposite to it (`IsOnBothSides`), and three of those
  along the axes light a mesh all round.
- **In a perspective a highlight is where the viewer sees it from where they stand**, so on a flat wall it fades from one end to the other. It was
  taken to be seen from one direction all over the mesh. A parallel view may name such a place too (`MeshLight.HighlightsFrom`), as what draws CAD
  models does.
- **Normals that are on the side that is seen already** (`MeshLight.IsSideGiven`), for a line of a few pixels along the edge of a surface: it is
  lit as the surface is, and its own triangles, which face the viewer, have no say in it. Its corners do not say where on the surface it is, so
  its highlight is seen from one direction, that to the viewer: in a perspective it is as the surface's in the middle of the view.
- **What is beyond a picture** (`PictureBeyond`, two more parameters of `VkTexture.CreateTiled`): the picture again, as before, or every other
  time its mirror image, or its edge drawn on, across and down each by itself.
- The lamps are in the 128 bytes that a draw has for all it says, as before. The colours of the material and of the lamps take ten bits a channel
  there for that, so a colour may come out a level lighter or darker than it did.

## 14.3

**A mesh region lights its surfaces by a lamp beside the viewer, and a mesh may be see-through, coloured by corner, or have a picture on
it.** (Upstream SdlVulkan.Renderer 9.4.) All of them are drawn between `BeginMeshRegion` and `EndMeshRegion`, sort by the depth of what the region has already drawn, and do
nothing where no region is open. Additive: the calls of `DrawMesh` there were stay, and what they draw is the same but for a level where a
channel is rounded. One thing is not additive: the push constants of the public `VkMeshPipeline` grew from 28 floats to 32, and from the
17th on they mean something else. A caller of `VkMeshPipeline.Draw` that builds the old block of 28 draws nothing and is told nothing;
`VkRenderer`'s calls need no change.

- **A light and a material** (`MeshLight`, `MeshMaterial`), for new overloads of `DrawMesh` and for all the rest. There was one direction
  for the lamp and the highlight, the lamp lit both sides of a surface, and a quarter of the colour stood for the ambient light, so a
  model was about as bright all round. Now the lamp may stand beside the viewer, a surface has an ambient, a diffuse and a specular
  colour, and all are lit by the law of Blinn and Phong. The side that is lit is the one that is seen, however a triangle is wound and
  whichever way its normals point; near an outline, where the normals of a rounded surface run on past it, the triangle says which side
  that is. A material may also have light that neither a picture on it nor its opacity takes down (`Mirrored`), such as the mirror image of
  what is around it. `MeshLight.FromBothSides` and `MeshMaterial.Of` are what the older calls had.
- **`DrawMesh(…, isSeeThrough: true)`: a mesh that lets what is behind it through.** Without it a colour whose alpha is below 255 replaces
  what was there, alpha included, and leaves a hole in a cached layer that is blended over the window later. The material's opacity is said of
  the mesh and not of each of its walls: only its surface nearest to the viewer is blended, so a bottle hides what is behind it once, and its
  triangles may come in any order. The mesh is drawn twice for that, first its depth alone (one triangle once). It hides what is drawn after it and lies
  behind it: draw the solid meshes first and then these, the farthest first.
- **`DrawColoredMesh`: a solid whose corners each have a material of their own** (`ColoredMeshVertex`, 32 bytes), which runs from one to the
  next: a scan, or a plot of stress.
- **`DrawTexturedMesh`: triangles with a picture.** It is multiplied with the ambient and the diffuse light, and the highlight lies on top
  of it. Drawn as a solid, a texel that is more than half there is solid and one that is less is a hole, depth included. With
  `isSeeThrough` what is behind it shows as far as the picture and the material let it.
- **`VkTexture.CreateTiled`: a texture for such a picture.** It repeats past its edges, and from afar it is taken from a smaller version
  of itself, without which a brick wall flickers with single pixels. `VkTexture.WithSmallerVersions` makes those, on any thread.
- The pipelines are built when one of them is first used. A mesh's push constants take 128 bytes, which is what every device has.

`MeshRegionKindsTests` holds each of them against pixels, and `MeshLightTests` what is worked out before a device is asked.

## 14.2

**Dependencies only: SharpAstro.Fonts 3.2, the Codecs packages at 4.8 and SharpAstro.AppShell 1.9.** Fonts 3.2 draws glyphs
through SharpAstro.Raster's `PolygonRasterizer`, which needs Raster 4.7 or later, so the nested DIR.Lib raises its Raster, Png
and Svg pins from 4.0 with it. A build beside a Fonts.Lib checkout, which compiles that checkout's HEAD, restores again.

- **The Codecs floor rises to 4.8 and AppShell's to 1.9.** A consumer that pins one of them lower raises its pin in the same
  change, or restore fails on a package downgrade (NU1605).
- The CPU renderer's ellipses take Raster 4.4's rule (a pixel is in the ellipse when its centre is) and move by up to a
  pixel. The GPU draws its own ellipses and does not change.

## 14.1

**A colour glyph in a palette of one hue: `ColorGlyphTint`** (upstream SdlVulkan.Renderer 9.1, on DIR.Lib 14.1). Set
`Renderer.ColorGlyphTint` and the bitmap atlas rasterizes colour glyphs (COLR, SVG, CBDT) in the tint's colours through
SharpAstro.Fonts 3.1's `GlyphTint`, keyed by the tint, so switching back finds them in their own colours still held. Text
that is not a colour glyph draws as before. `ColorGlyphTintTests` holds it on a one-glyph Noto Color Emoji subset (OFL
beside it). Additive. DIR.Lib 14.1 takes SharpAstro.Fonts 3.1, so a consumer building this repo from source needs Fonts
3.1 or later. Also upstream's fix to the inspector's `McpException` cref (CS1574).

## 14.0

**On DIR.Lib 14.0** (was 12.4), with upstream SdlVulkan.Renderer 9.0 taken: the renderer builds on the raster types
from `SharpAstro.Raster` and the glyph rasterizer from `SharpAstro.Fonts`, both of which DIR.Lib now reaches through
packages (Codecs 4.0, Fonts.Lib 3.0). The major number follows DIR.Lib's. What a consumer meets:

- `RgbaImage`, `RGBAColor32`, `ContentTransform`, `Rotation90`, `CoverageMask` and `PolygonRasterizer` are
  `SharpAstro.Raster` types (namespace `SharpAstro.Raster`); `ManagedFontRasterizer`, `GlyphIdentity` and the glyph
  bitmaps are `SharpAstro.Fonts.Rendering`'s. The renderer's own sources take both namespaces as global usings (the
  csproj), as upstream does; a consumer building this repo from source needs the same `using`s in its own code.
- `Rgba32` is gone (Codecs 4.0): `RGBAColor32` is the one colour type, and `LerpTruncated` is the old `Rgba32.Lerp`.
- Every SharpAstro codec package a consumer references must be 4.x: a 3.x `SharpAstro.Raster` beside
  `SharpAstro.Codecs.Abstractions` 4.x defines `RGBAColor32` twice (CS0433). The inspector's `SharpAstro.Png` is 4.0.
- `VkRenderer` and the cached-layer and thumbnail-capture paths change only for the moved types (upstream 9.0); no pixel
  moves.

DIR.Lib 14.0's own notes, MIGRATION.md 13.0 and 14.0, have the rest.

## 12.1

**A CPU fill pays for its own pixels, not the surface's** (DIR.Lib, ahead of its 12.8). Nothing in the renderer's own
source changes. `PolygonRasterizer` and `CoverageMask` clear, hand over and composite only the columns a fill touched,
where every row a fill covered was cleared and walked across the whole surface width; no pixel moves. A CPU page render
of a dense architectural sheet at 2048 px went from 1,354 to 362 ms. `CoverageMask.MaxRow(y, x0, values)` is new, and
a transparent `FlushTo` now clears what it gathered instead of leaving it for the next operation.

## 12.0

**On DIR.Lib 12.4** (was 11.140). The major number follows DIR.Lib's, whose 12.0 only renamed its packages
(`SharpAstro.DIR`); assemblies and namespaces keep their names, and a consumer that builds this repo from source changes
nothing. Nothing in the renderer's own source changes. What a consumer will meet from DIR.Lib:

- A label with an emoji is measured in the faces it is drawn in (12.4), so a button or tab with one is as wide as its
  words, also where only `EmojiFontPath` is set. Text without an emoji measures as before.
- A child in its narrow form is placed by the height it draws (12.3): a segmented bar that wraps no longer covers the
  line below it.
- A text field without the keyboard keeps a long value inside its box and ends it in an ellipsis, with the whole text on
  hover (12.3).
- A bare `http(s)://` or `www.` address in Markdown is a link (`MdLink.IsAutolink`), and a link with an `OnLink` shows the
  pointer cursor (12.2).
- `SharpAstro.Png` and `SharpAstro.Svg` 3.45 (12.1), so the inspector takes `SharpAstro.Png` 3.45 here too (was 3.42). A
  consumer that pins either below 3.45 gets NU1605 on restore.

## 11.113

**Tell the host which pointer pressed** (upstream 8.2, #238). New public enum `PointerSource` (`Mouse`, `Touch`, `Pen`) and
`SdlWindowView.CurrentPointerSource` (also on `SdlEventLoop`): read it inside `OnMouseDown`, `OnMouseMove`, `OnMouseUp` and
`OnPointerInput`. The releases and moves `PointerHold` makes itself belong to the source whose button they end (a takeover's
old owner), and the move and press after a takeover to the new source; a wheel tick reads the source of its mouse id. It is null
outside a dispatch (also after a handler threw) and during `PointerLeft` and the pinch callbacks.

`SdlWindowView.PenSeen` and `OnPenSeen` (also on `SdlEventLoop`) tell a host once, before the first pen press is dispatched,
that a pen exists: from the pen coming into range, a pen motion or a pen press, never from a mouse or touch. A pen belongs to
the machine, so every open window is told, and a window opened later starts with `PenSeen` true and gets no callback.

The debug inspector can press as a finger or a pen (#238): `click`, `clickLabel`, `drag`, `move` and `pressHold` take an optional
`source` (`mouse`, `touch` or `finger`, `pen`, any case; absent or blank is mouse, anything else is refused with the accepted values
and nothing is dispatched), which the host reads as `CurrentPointerSource` on every press, move and release, a `pressHold` release
included. A pen source also sets `PenSeen` and fires `OnPenSeen` once, before the press, as a real pen does. The inspector stays
outside `PointerHold` and raises no finger, so `ActiveFingerCount` stays 0 for touch. `InspectorClient` gains overloads of
`ClickAsync`, `DragAsync` and `MoveAsync` with a required `source` (the existing methods keep their signatures and send none), and
the MCP tools `click`, `click_label`, `drag`, `move` and `press_hold` an optional `source`; an app built before 11.113 ignores it.

Purely additive: no callback, public signature or DIR.Lib record changed, and a host that sets neither sees the same events and
redraws as before.

## 11.112

**A press belongs to the pointer that made it** (upstream 8.1, #236). SDL reports the mouse, a pen and a touchscreen as separate mouse ids that
all drive one cursor, so a pen stroke with the mouse parked, or a resting palm that SDL turns into touch-mouse events, got stray
points (and sometimes the stroke's own release) mixed in. The new internal `PointerHold` (owned by `SdlWindowView`, reached through
its `PointerDown`/`PointerUp`/`PointerMotion` entry points) decides, and its doc comment holds the rule and the reasons:

- While a button is held, only the source that pressed it (mouse, touch mouse or pen mouse) moves the pointer; motion from another
  source is dropped and never touches `MouseX`/`MouseY`. With nothing held, all three hover as before.
- The owner's release goes out at the owner's own last position when another source's motion was held back since its last event,
  because SDL has one shared position and on Windows sends the pen's lift before the pen's motion.
- A press by another source takes the hold over (the owner's buttons are released at its last position, then a move, then the
  press), so a lost release is cleared by the next press; a touch press while a pen holds is the palm and is ignored, and a source
  whose press was ignored or whose buttons were released for another (a pen included) stays silent until each of those buttons is
  up, and each of those releases is dropped once, so the host never sees a release twice.
- The owner's second button, pressed after a stray move, goes out at the owner's own position, not the other source's.
- No button is left stuck, on every platform (Android included, whose cancelled stroke sends only the pen leaving range): a pen
  ends on SDL's pen-up and on leaving range (and a mouse-source release during a pen stroke is
  dropped, so a mouse resync cannot cut it short); a mouse or touch owner's motion that lacks a held button releases it; a press
  of a held button releases it first; a release stamped with another window goes to the view that holds that source, at the owner's own position (the event's
  coordinates are relative to the other window).
- Focus lost puts the hold in doubt rather than ending it (SDL's capture still delivers the release, and a tab torn off loses
  focus mid-drag): the owner's next motion with its button down clears the doubt, another source's first motion or press ends it.
- `SDLVK_FRAME_LOG`'s input line gains "held back": the events the hold dropped, so a person with a pen can see the stray mouse
  events are the ones removed (`InputTrace.Summary.HeldBack`).

**A pen is not a finger** (#236, its last point). The issue asked whether a palm resting beside a drawing pen counts as a finger.
It did, and SDL 3.4.0 is why: it also reports a pen as a finger (touch id `PenTouchID`, finger id 1), and on Android and iOS a mouse
as a finger of `MouseTouchID`, and `ActiveFingers` was keyed by the finger id alone. So a palm plus the pen was two fingers, a pinch
began, and a host that drops mouse events at two (the PDF viewer) lost the stroke and its release. The finger rules now live on
`SdlWindowView` (`FingerDown`/`FingerMotion`/`FingerUp`, with the touch id, finger id and pixel position; motion also takes whether the
device is direct), so tests run what the loop runs; the loop only reads the SDL event:

- A finger of `PenTouchID` or `MouseTouchID` is not counted and takes no part in a pinch.
- `EventType.FingerCanceled` is a finger up, in the dispatch and in `InputTrace`. It was not handled, so a palm the system rejected
  stayed in the count for good and every later touch counted as two.
- While a pen holds a press, `ActiveFingerCount` reads 0 and no pinch is dispatched. A pen press that lands during a pinch sends
  `OnPinchEnd` once, with the count already 0 before anything the press sends (the takeover's touch release included). It stays 0
  until the pen's release has been dispatched.
- Fingers that lift during the pen's hold send no `OnPinchEnd` (a host clears its drag on it, which would end the stroke). Fingers
  still resting when the pen lifts count again but do not pinch from the old distance: a finger must land anew.

`DebugInspector` still calls the `DispatchPointer*` methods directly and stays outside the hold.

Upstream's 8.0 is not in this take: it only moves the package ids under the `SharpAstro.` prefix (and gives those packages
their READMEs), and that rename comes with its own take.

## 11.111

**The loop runs DIR.Lib's motion clock, and the caret's frame is a cause of its own** (upstream 7.127 to 7.129). The DIR.Lib
submodule moves from 11.103 to 11.140 (the first line with `MotionClock` is 11.130), and the `DIR.Lib` package pin with
it. 11.140 (DIR.Lib #408) makes an open popover's backdrop end the router's tooltip and hover lookups, so a run covered
by an open list stays silent.
- 7.127: `SdlEventLoop` sets each window's `WindowUiSettings.MotionMilliseconds` once per committed frame from its
  `TimeProvider`, beside the caret phase, and owes another frame after one whose UI reported `IsMoving`, paced at the
  window's frame interval (`MotionPacing.NeedsRedrawAfter`); a window at rest owes none. Switch and BusyButton animate with
  no host wiring. A surface that paints without widgets must call `NoteFrameBegin` each paint pass, or `IsMoving` stays up
  and the window owes a frame every interval.
- 7.128 is the AppShell 1.8 pin this fork already took as 11.110.
- 7.129 (#228): `SdlWindowView.RedrawPendingForCaret` and `RedrawPendingForCheckPointerMovesAndCaretAlone`, forwarded by
  `SdlEventLoop`; `RedrawPendingForCheckAndPointerMovesAlone` and `RedrawPendingForPointerMoveAlone` are now false for a frame
  the caret is behind. The loop reads the caret once when it commits to a frame (`CaretBlinkPacing.AtCommit`), so the phase a
  frame paints is the one its check was told about.
- #230: `SdfAtlasValidationTests` traces the eviction flood's phase 2, and `.github/workflows/sdf-flood-repeat.yml` (dispatch
  only, with the fork's recursive submodule checkout) runs the test project N times to measure it.

## 11.110

**SharpAstro.AppShell 1.8.** The AppShell pin moved from 1.5.* to 1.8.*, as upstream did (SharpAstro/SdlVulkan.Renderer#226, 7.128). 1.8 adds `ICredentialStore`, `WindowsCredentialStore` and
`FileCredentialStore` (AppShell #12), which the Drawboard PDF Viewer pins 1.8.* for (its assistant key, #561); the viewer and this fork agree on one AppShell line again (#564). `IActivatableWindow` is unchanged.

## 11.109

**Small text keeps its ink** (upstream 7.126). Below 4 px/em the MTSDF shaders give each pixel the glyph's ink averaged
over it instead of two point samples of the field: a grid of reads over the part of the pixel's footprint inside the
glyph's cell, times the share of the pixel that part covers, blended with the two-sample coverage between 4 and 3 px/em.
A box-filtered glyph's quad is widened by a pixel (times |cos| + |sin| when turned) so a glyph smaller than a pixel still
reaches the pixels it overlaps. Two samples had stopped measuring a glyph that small: its ink depended on where it landed
(0.45 to 1.5 times its area at 3 px/em), and below 1.5 px/em glyphs went missing, so a page of small text viewed whole
drew blank where pdfium draws grey. `TinyGlyphInkTests` holds the ink to the glyph's area from 0.5 to 9 px/em. The cost
is in that range only: persistent MTSDF on `tools/SlugProbe`'s page (GTX 1070, 4x MSAA) 3.27 to 7.9 ms at 1 px/em,
0.39 to 1.47 ms at 3 px/em, unchanged at 6 px/em.

## 11.108

**Memory counters, fewest swapchain images and Trim** (upstream 7.122). `VkRenderer.MemoryStats` reports atlas pages and
bytes, the Slug store, the vertex ring and the swapchain image count; `VulkanContext.PreferFewestSwapchainImages` asks for
the surface's minimum image count instead of one more. `VkRenderer.Trim()` releases the atlas pages, the Slug store, the
vertex ring and the swapchain between frames, and the next frame begin rebuilds them, drawing the same pixels.
`SdlEventLoop.TrimWhenHidden` (off by default, desktop only) trims a view when its window is hidden or minimised and
rebuilds it when the window is shown again.

**The caret rests** (upstream 7.123). A focused field's caret stops blinking and rests, drawn, once
`SdlEventLoop.CaretRestsAfter` (5 s by default) has passed since the last event; resting, it owes no frames and no longer
caps the loop's wait at 16 ms. A window that kept a field focused drew two frames a second for as long as it was open.
`Timeout.InfiniteTimeSpan` keeps the old behaviour.

**The inspector watches no directory** (upstream 7.124 and 7.125). Its content root is the install directory and config
reload is off, through an in-memory source of its own that survives the builder's rebuild. Started by an MCP client in a
source tree, it had been woken by every file a build or git renamed under it.

## 11.107

**Incremental present** (upstream 7.121, merged as #216 under the title 7.119). Where the device offers
`VK_KHR_incremental_present`, each present can name the rectangle that changed since the last present that was made, fed
by `AddFrameDamage` and `MarkFullFrameDamage`; a dropped frame's damage carries to the next present, and the present is
whole before a swapchain's first present, after a full frame, on an HDR frame, after a failed present and on a rotated
swapchain. On by default only on a software rasteriser (the only place it was measured, with no difference from noise);
`SDLVK_INCREMENTAL_PRESENT=1` turns it on elsewhere and `=0` refuses it. `SDLVK_FRAME_LOG` says what each present named.

## 11.106

**The saved pipeline cache carries a checksum** (upstream 7.120). The file is a magic number, a format version and a
SHA-256 of the cache data, then the data; on load the checksum is checked before the device header, so a body damaged
behind an intact header is refused rather than handed to the driver, and the log says which check refused it. A file
written by 11.105 is rebuilt once. (Upstream 7.119, the incremental present, is not merged upstream yet and is not in
this take.)

## 11.105

**A pipeline cache per device, saved where the app says** (upstream 7.117 and 7.118). Every pipeline was built without a
`VkPipelineCache`, so the driver compiled the same SPIR-V again for every set: 82 to 99 ms for the first set in a fresh
process on the Adreno X1-85, 71 to 88 ms for each after it. Now `VulkanDevice.PipelineCache` is made with the device and
every pipeline is built through it; set `VulkanDevice.PipelineCacheDirectory` before the first device and it is loaded
from there and saved on dispose, checked against the device's header first and written atomically. Measured: the first
launch 69 ms, every launch after it 4 ms, a set rebuilt in the same process 1 ms. With no directory the cache lives as
long as the device. 7.118 also saves it in the background as each pipeline set is built, not only on dispose,
so a run that is killed or crashes keeps what it built (launches that killed themselves: 86 ms, then 6 and 7 ms).
Additive only.

## 11.104

**`BetweenFramesCollector` and `SdlEventLoop.BetweenFrames`** (upstream 7.115 and 7.116), on **DIR.Lib 11.103**. Set
`loop.BetweenFrames = new BetweenFramesCollector()` and the loop asks it after every presented frame, right after
`OnPostFrame`: once most of the runtime's gen-0 budget has been allocated since the last collection it collects
generation 0 there, between frames, rather than letting the runtime start one at an allocation inside the next paint.
The threshold is learned (7.116): three quarters of a running average of what the runtime allowed between the
collections it started itself, between 1 MB and the constructor's 4 MB. A fixed 4 MB never fired in the PDF viewer,
whose runtime collects after 3.2 to 4.1 MB; learned, 20 of 22 gen-0 collections in a driven pan and zoom ran between
frames. Null (the default) changes nothing.
DIR.Lib 11.103 stops a trimmed run (a tab title) allocating every frame, keeps `PaintLayout`'s depth stacks between
paints and adds `IPixelWidget.CollectRegisteredTextInputs`. Additive only.

## 11.103

**On DIR.Lib 11.102** (upstream 7.114), which adds `KeptLayout<TKey>`: a widget's arranged tree kept from one frame to
the next while everything its build reads stands, still painted every frame so its regions and hover stay live. The PDF
viewer keeps its hint bar and tool palette with it. Nothing in the renderer's own source changes. Additive only.

## 11.102

**Dependencies to their latest releases, on DIR.Lib 11.101** (upstream 7.113). DIR.Lib 11.101 (was 11.99: 11.100 keeps
a `TabBar` strip's tree between frames and lets `FontFallbackResolver` measure a span without allocating, 11.101 takes
Svg 3.42), SharpAstro.AppShell 1.5 (was 1.4: `AppIdentity.Claim` does nothing inside an app package, and
`AppIdentity.IsPackaged` asks) and, for the inspector, SharpAstro.Png 3.42 (was 3.41). Nothing in the renderer's own
source changes. The AppShell line here is live (there is no fork of it), so a consumer that pins AppShell itself moves
with it. Additive only.

## 11.101

**BC1 textures, an eighth of RGBA; on DIR.Lib 11.99** (upstream 7.112).

- `VkTexture.CreateDeferred` takes `VkFormat.Bc1RgbUnormBlock`: BC1 blocks, 8 bytes for every 4×4 pixels, a partial
  block at an edge that is not a multiple of 4. A 3164×4096 page scan is 6.2 MB on the GPU and in the upload, where its
  RGBA is 49.4 MB. Encoding is the caller's.
- The device enables the `textureCompressionBC` feature wherever it is offered (no feature was enabled before, and
  none other is now). `VulkanDevice.SupportsBc1Textures` says whether BC1 can be sampled with linear filtering; every
  desktop GPU and lavapipe can, and `CreateDeferred` refuses BC1 on a device that cannot.
- `VkTexture.ImageBytes` is a texture's pixels in its own format, for a memory budget that counted every texture as
  RGBA. `Bc1TextureRenderTests` draws solid-colour blocks and reads each one back. Additive.

## 11.100

**Many textured quads off one texture in one draw, a redraw check paced to the refresh, iOS frameworks from the
package; on DIR.Lib 11.99** (upstream 7.109-7.111).

- **`VkRenderer.DrawTexturedQuadRegions(textureSet, quads)`** draws a span of `TexturedQuad` off one texture with one
  bind and one draw, where `DrawTexturedQuadRegion` took both for every quad. A page of small images packed into one
  atlas texture used to pay a draw per image; in the PDF viewer a sheet of 1,365 raster strips goes from 1,365 draws to
  4, and its redraw from 4.7 to 1.7 ms of GPU (Adreno X1-85). The pixels are those of the quads drawn one call at a time
  (`TexturedQuadRegionsRenderTests`). Additive.
- **The redraw check is asked once a refresh, not on every wake** (`RedrawCheckPacing`): a burst of input asked
  `SdlWindowView.CheckNeedsRedraw` thousands of times a second. **BEHAVIOUR CHANGE** for a host that used the check as
  a once-per-pass hook. `SdlWindowView.IdleCheckInterval` lets an idle host say when it next needs asking, and
  `SdlEventLoop.Wake()` asks sooner from any thread. `RedrawPendingForCheckAndPointerMovesAlone` says what a pending
  frame is owed to.
- **The render thread asks Windows for full speed** (`RenderThreadQos`), so a hybrid processor does not run a
  background window's frames on an efficiency core. **Text outside a partial repaint is not shaped** (`TextCulling`).
  `SDLVK_FRAME_LOG` has an input line (`InputTrace`). Line boxes and `FillRectangles` no longer allocate a temporary
  array per rectangle.
- **An iOS app gets SDL3 and MoltenVK** through `buildTransitive/SdlVulkan.Renderer.targets`, and the mobile hosts log
  to a readable default (`MobileLog`). Nothing changes for a desktop consumer.

## 11.99

**Dependencies to their latest releases, on DIR.Lib 11.99** (upstream 7.108). SharpAstro.AppShell 1.4 (was 1.2: 1.3
adds `CrashTrace`, 1.4 `DesktopAccent` and `DesktopAppearance`, all opt-in) and, for the inspector, SharpAstro.Png 3.41
(was 3.14). DIR.Lib 11.99 takes SharpAstro.Svg 3.41 and changes nothing else. Nothing in the renderer's own source
changes. The AppShell line here is live (there is no fork of it), so a consumer that pins AppShell itself moves with it.
Additive only.

## 11.98

**The debug inspector in Release behind an opt-in, glyph atlases that never touch the GPU under a recording frame, a
bounded software rasteriser, pointer-leave and the caret blink from the loop, Y'CbCr planes to an HDR texture; on
DIR.Lib 11.98** (upstream 7.89-7.107). Nothing here changes what a frame draws on a GPU.

- **The debug inspector is in Release, off unless asked for** (upstream 7.96, 7.97, #179, #182). `DebugInspector` and
  `DebugInspectorOptions` are no longer `#if DEBUG`: call `Attach` unconditionally. It starts only with `DIR_INSPECTOR=1`
  and `DIR_INSPECTOR_TOKEN` set, and every request must carry the token; otherwise it returns an inert inspector (no
  socket, no registry file, no loop hook). A Debug build stays always-on when `DIR_INSPECTOR` is absent.
  `GpuFaultInjection` and the `gpuFault` verb stay DEBUG. A trimmed or NativeAOT publish drops the inspector unless it
  sets DIR.Lib's `DIR.Lib.Inspector.IsSupported` switch (`-p:DirInspectorSupport=true` for a package consumer). **A
  consumer that builds this repo from source does not get that default**: it arrives through DIR.Lib's
  `buildTransitive` targets, which only a package reference imports, so a source consumer imports
  `DeviceIndependentRenderingLibrary/src/DIR.Lib/buildTransitive/DIR.Lib.targets` in its app project or sets the
  `RuntimeHostConfigurationOption` itself. Upstream measured the switch with `tools/InspectorAotProbe` (win-x64
  NativeAOT): 2,560 bytes over the same app without `Attach` when off, 1.66 MB when on.
- **`SdlVulkan.Renderer.Inspector.Client`** (upstream 7.96): a typed async `InspectorClient` (connect by pid and token,
  one method per verb) and `InspectorException` carrying the server's own text. The registry reader, discovery and
  socket client moved into it from the MCP sidecar, which is now built on it. A `screenshot` on a window minimised
  after the request fails within the present budget instead of leaving the capture armed.
- **One rule for when a glyph atlas may touch the GPU** (upstream 7.103, 7.105, #187, #193). A draw-path call never
  destroys, recreates or rewrites an object the current or an in-flight frame uses; it records the need, and the
  change happens at the next `BeginFrame`, in the pre-pass upload, or through `DeferDestroy`. The bitmap atlas
  (`VkFontAtlas`, colour and emoji glyphs) grew on the spot, rewriting a descriptor set the recording command buffer
  had bound: it now grows at the next frame start into an image, view and set of its own, and the glyph that did not
  fit is skipped for that one frame. The MTSDF atlas's evict-all sends each page through `DeferDestroy` instead of a
  bounded wait. Each atlas has a validation-layer test that floods it through grow, eviction and a dropped frame.
- **Glyph atlases start transparent** (upstream 7.95, #178): a fresh atlas image is cleared once before its first
  upload, so linear filtering at a glyph's edge never blends in undefined texels (a one-pixel line on Metal).
- **A software rasteriser's cost is bounded, and a full repaint is drawn once** (upstream 7.98, #181). On a device
  that rasterises on the processor (`VulkanDevice.IsSoftwareRasterizer`) frames are paced by what they cost
  (`FrameCostPacing`, `SdlEventLoop.FrameProcessorShare`, `MaxFrameHold`) and the frame is kept in one image the
  swapchain images are copied from (`VulkanContext.RetainsFrame`; `SDLVK_RETAINED_FRAME=1` or `=0` forces it). A GPU
  takes neither.
- **The pointer leaving the window is an event** (upstream 7.102, #173): `SdlEventLoop` turns SDL's window
  mouse-leave into DIR.Lib's `InputEvent.PointerLeft`, withheld while a button is down so a drag that runs off the
  window keeps its moves and release.
- **`RedrawPending` and `RedrawPendingForPointerMoveAlone`** (upstream 7.89, 7.91, #172, #174) on `SdlWindowView` and
  `SdlEventLoop`: an app that narrows a frame's damage for one cause can tell whether anything else also asked for the
  frame. The inspector's `move` arms a frame the way a real pointer does.
- **The event loop owns the caret blink** (upstream 7.106, #200): with `SdlWindowView.Ui` set, the loop puts
  `CaretBlink.PhaseAt` of its `TimeProvider` on the window's settings before each frame and wakes at each phase change
  only while a field has the keyboard. A window with no focused field, or no `Ui`, draws no frame for the caret.
- **`ShutdownDrain.PumpUntilComplete(loop, task)`** (upstream 7.104, #140) pumps the loop while background work drains
  after `Run` returns. A window or context disposed off its own thread throws in Debug and logs once in Release.
- **Y'CbCr planes to an HDR texture on the GPU** (upstream 7.107): `VkTexture.CreateDeferredFromYCbCr` converts a
  decoder's planes in a compute shader into the float texture `DrawHdrImage` takes. `tools/BakeShaders` and the
  stale-bake check take `*.comp`.
- **Groundwork for iOS, and Vulkan through MoltenVK on Apple** (upstream 7.90, 7.92-7.94): `SdlVulkanIosApp` and the
  bring-up both mobile hosts share (`MobileHost`), in the plain `net10.0` assembly, so there is no new target and no
  new workload. Mouse coordinates are multiplied by the window's pixel density, which is 1 everywhere but iOS.
- **Left out, as before:** the Debug twin package and its check, and the preview-package path upstream's workflow
  gained (this fork publishes nothing). Upstream 7.99 and 7.100 are lockstep rebuilds with no code.
- **DIR.Lib 11.98** (the submodule goes from 11.57 to 11.98). What a consumer of this repo will meet:
  - **SharpAstro.Fonts 2.0 and SharpAstro.Svg 3.40** (11.78, 11.80, 11.82): SVG icons and images (`IconBaker`,
    `VectorIcon`). Fonts is a major number because its own `Rgba32` is gone; `RGBAColor32` converts to and from
    `SharpAstro.VectorGraphics.Rgba32`.
  - **Behaviour changes:** a stack declared `WithScroll` whose controller draws a bar measures its cross extent with
    the bar column added (11.66); a node whose border is rounded on all four sides fills its background inside that
    outline (11.72); what is painted over something takes the pointer from it (`Node.IsSurface`, 11.86).
  - **New, additive:** declared borders, shadows and focus rings on a node (11.68, 11.88, 11.98); theme-driven
    Button, Hyperlink, Chip, Split button, Toggle tile, Slider, Dropdown and Setting row (11.93, 11.96, 11.97); a
    segmented control, an icon toggle and `Node.NarrowForm` (11.89); a notifications component with toasts (11.83,
    11.86, 11.88, 11.91, 11.94, 11.95); floating child windows (11.85); the menu panel's Back and close controls,
    Tab between them, and F1 for its keys (11.69, 11.74, 11.79, 11.81); a declared list cursor (11.61);
    `InputEvent.PointerLeft` (11.59); `WindowUiSettings.CaretPhase` (11.84); prototypes as JSON documents (11.75,
    11.77); wireframe overlap checks in a unit test (11.60); the inspector core in Release behind
    `DIR.Lib.Inspector.IsSupported` (11.70, 11.73, 11.76).

## 11.58

**Meshes can carry a specular highlight** (upstream 7.88). `VkRenderer.DrawMesh` gains an overload taking a highlight
colour and a Blinn-Phong exponent, added on top of the two-sided diffuse shade, so a dark part facing the light still
catches it. The highlight assumes a headlamp, where the half vector is the light direction and n.h is the lambert term.
The mesh pipeline's push constants grow from 96 to 112 bytes; the existing overload pushes no highlight and draws exactly
as before.

**A mesh can be drawn from a buffer the caller keeps.** `DrawMesh(VkBuffer, byteOffset, vertexCount, ...)` draws a range of a buffer made with `CreatePersistentVertexBuffer`, so a model drawn on every frame of an orbit is uploaded once rather than copied through the frame's vertex ring each time (a 630,000-triangle CAD model was 45 MB a frame). The span overloads are unchanged.


## 11.57

**HDR images: an opt-in scRGB swapchain, float textures and `DrawHdrImage`; a memory target and suspend for hidden
WebViews; on DIR.Lib 11.57** (upstream 7.84-7.87). Nothing here changes what an SDR context draws or costs.

- **HDR, per context and opt-in** (upstream 7.84, #165). `VulkanContext.Create`, `CreateForSharedDevice` and
  `CreateOffscreen` take `hdr` (default false). Where the surface offers scRGB (`R16G16B16A16_SFLOAT` in
  `EXTENDED_SRGB_LINEAR_EXT`) the frame still renders into an 8-bit SDR layer, so every pipeline, blend, MSAA resolve,
  cached layer and readback is the SDR path's, and `EndFrame` composites the queued HDR images and that layer onto the
  float image. An SDR context allocates no layer, pass or composite pipeline. `VkTexture.CreateFromRgbaFloat` and
  `VkRenderer.DrawHdrImage` draw scene-linear floats, tone-mapped on any 8-bit target. `SdlVulkanWindow.HdrDisplay` and
  `HdrDisplayChanged` carry what SDL says about the window's display; `VulkanContext.ApplyHdrDisplay` follows a move to
  another display. Upstream measured no SDR regression beyond noise on the Adreno X1-85 (`tools/SdrFrameBench`, new).
- **WebView** (upstream 7.86, #168): `INativeWebView.SetMemoryUsageTarget`, `TrySuspendAsync` and `Resume`, for a host
  that keeps a page loaded in a hidden window. WebView2 only; WebKitGTK does nothing.
- **Upstream 7.85** fixed its Release package depending on `DIR.Lib.Debug`. This fork packs nothing and reaches DIR.Lib
  through the submodule, so it never had that dependency, and the pack check upstream added for it is left out with the
  rest of the Debug twin.
- **DIR.Lib 11.57** (the submodule goes from 11.55 to 11.57): the I-beam over selectable text and a press that reaches five
  letters beside it (11.56), a table divider that follows the pointer (11.57), and a build with no warnings.

## 11.55

**DIR.Lib 11.55: SharpAstro.Fonts 1.17 and the `.sdfg` glyph cache at format 8.** No change to this repo's code; the DIR.Lib
submodule goes from 11.51 to 11.55 (the fork's sync of upstream 11.52-11.55).

- **Fonts 1.17.** CFF glyphs that use flex draw (they were displaced past the flex: C# in Depth's NewBaskerville came out as
  smears), accented composites draw (a German homework sheet's ä, ö and ü were blank), and a bare CFF's built-in encoding is
  read (the same sheet drew `bardbl` for every bullet and nothing for `(`, `=` or `∈`).
- **`.sdfg` format 8.** Fields built from the old outlines are discarded and rasterized again on first use, so a cache file
  cannot go on serving them.
- **Also in DIR.Lib 11.52-11.54:** `CanvasViewport`, the grouped tree table, and a `PanZoomController` fix; nothing here
  uses them.

## 11.51

**Slug text beside MTSDF: a glyph's outline drawn by its own coverage on the GPU, and a probe that A/Bs the two on one page**
(upstream 7.82-7.83, #162), on DIR.Lib 11.51 (the Slug glyph encoder, the layout measure memo and scroll culling, and
`TextSelection`). This fork's 11.46-11.50 never shipped on their own; the DIR.Lib submodule went from 11.45 to 11.51 here.

- **What it is.** Eric Lengyel's Slug algorithm: each glyph is encoded once on the CPU (DIR.Lib's `SlugGlyphEncoder`)
  into a blob of curves and bands, and the fragment shader computes the outline's coverage at every pixel from it. There is
  no atlas, no field to magnify and nothing that depends on the pass's sample count, so the edge is exact at any size and
  as smooth on `SingleSampleMainPass` as on a 4x multisampled pass. MTSDF stays; Slug is the choice where size varies
  widely, or the glyph set is large (CJK).
- **The store.** `VkSlugGlyphStore` (internal, one per renderer, created on first use): ONE growable device-local storage
  buffer of the encoded glyphs, keyed by glyph identity as `VkSdfFontAtlas` keys its cells. A miss never blocks: the
  glyph is queued for encoding on worker threads and skipped this frame (`FontAtlasDirty` asks for another). Blobs reach the
  buffer through the deferred upload path, in the frame's command buffer before the render pass, a bounded number of words a
  frame. A full buffer doubles by copy into a new buffer, with a new descriptor set, and the old one goes through
  `DeferDestroy`: no `vkDeviceWaitIdle`, no stall. It has its own descriptor-set and pipeline layout
  (`VulkanDevice.SlugDescriptorSetLayout` / `SlugPipelineLayout`), so the shared layout and the 84-byte push block are
  untouched.
- **Shaders and pipelines.** `slug.vert`, `slug.frag` and `sluginst.vert` (which shares `slug.frag`), baked to SPIR-V as
  the others are. `VkPipelineSet.SlugPipeline` and `SlugInstancedPipeline` exist on every pass shape: with and without the
  depth attachment, multisampled and the single-sample pass. `slug.frag` takes a pixel's footprint in em space as the
  length of `(dFdx, dFdy)` of each em coordinate, not `fwidth` as the Slug reference shader does: it is exact for any
  rotation (`fwidth` overstates a rotated pixel's span by up to the square root of 2 at 45 degrees), so rotated text
  differs a little from another Slug implementation's.
- **API.** Batch: `BeginSlugGlyphBatch(color, fontSize)`, `AddBatchedSlugGlyphAtBaseline` / `AddBatchedSlugGlyphAtBaselineByGid`
  (rotation, horizontal scale, ink-left), then `EndGlyphBatch`: one draw however many glyphs. Persistent (a page laid
  out once and kept): `WriteSlugGlyphInstance` writes one `SlugInstanceFloats` instance per glyph and
  `DrawPersistentSlugGlyphs(buffer, byteOffset, count, color, originX, originY, scale)` draws a page's glyphs of any size
  in ONE draw per colour, where `DrawPersistentSdfGlyphs` takes one per colour and atlas page. New public:
  `SlugDrawCalls` (was internal) and `SlugStoreStats` (glyphs, words used and capacity, growth count, failures,
  pending), so a consumer can see what the store is doing.
- **Tests.** The shader's coverage is held to a CPU port of itself (`SlugCoverageOracle`) on DejaVu and on three dense CJK
  glyphs (a committed Noto Sans JP subset, OFL), at 12 and 200 px, in both pass shapes, no pixel more than 8/255 off;
  the instanced path against the oracle through a rotation and a horizontal stretch and against the batch path; the
  store's encode, upload, growth and dropped-frame handling; and the probe's page (below), all under the validation layer
  when the host has it.
- **`tools/SlugProbe`**, run by hand (own csproj, not in the solution, not packed): draws one A4-like page, 794 x 1123 px
  of 15 px DejaVu Sans text with a heading and a CJK block (3183 glyph quads, 3 colours), as persistent MTSDF and as
  persistent Slug on a headless offscreen context, and prints draws and GPU ms per frame (timestamps), the worst
  number of curves a pixel's two rays walk on the densest CJK glyph (counted from the blob as the shader walks its bands
  and sorted lists), one dense CJK glyph alone at 300 px (first draw and after), and the longest frame while a burst of
  1200 new glyphs misses the store and makes it grow. Exit 0, or 2 with no Vulkan device. `SlugProbeSmokeTests` runs the
  same page code for a few frames on the offscreen fixture. #162's bars, measured by upstream on a Qualcomm Adreno X1-85
  (Windows on Arm, Vulkan 1.4.295, 300 frames each, MSAA x4; the tiler's frame totals are reliable, its section times are
  not, so only totals are reported):

  | | MTSDF | Slug |
  |---|---|---|
  | draws a frame, whole page | 3 | 3 (one a colour) |
  | GPU ms a frame, median / p95 | 0.245 / 0.246 | 0.824 / 1.384 |
  | dense CJK glyph (U+9B31, 186 curves) alone at 300 px, GPU ms first draw / after | 0.053 / 0.032 | 0.133 / 0.111 |

  Worst per-pixel curve count on that glyph: 37 at 15 px and 38 at 300 px (the horizontal and vertical ray together;
  23 and 22 for the worse single ray; the longest band list is 41 of the glyph's 186 curves, so the bands cut a pixel's
  walk to a fifth of the glyph). A burst of 1200 new glyphs took 26 frames to land and grew the store four times (65 536
  to 1 048 576 words); the longest frame was 2.5 ms wall, 0.93 ms GPU, against a 0.92 ms steady median wall frame: a growth
  is a copy in the frame, not a stall. At MSAA x1 the page is 0.208 ms (MTSDF) and 0.649 ms (Slug) and the burst's
  longest frame 8.9 ms wall (one noisy frame; the same run's GPU longest is 1.7 ms). So on this GPU Slug costs about 3x
  MTSDF's fragment time at reading size; in return it needs no atlas page, so a page of any sizes and any glyph
  count is one draw a colour. The MTSDF page here is three draws only because its glyphs fit one atlas page.
- **Inspector (upstream 7.82).** `screenshot` on a minimised window restores it, waits for the first presented frame and
  captures, reporting that it un-minimised; `reminimize: true` puts it back. With no present inside a short budget it fails
  at once instead of wedging. A new `resize` verb (host command and MCP tool) takes `width`/`height` in window pixels,
  un-maximises if needed, clamps to the display work area and answers when a frame at that size has been laid out, and
  `screenshot` takes optional `width`/`height`: it resizes, captures and puts the window back as it was. The inspector
  `selftest` parses `ping` with `GetRawText` and takes a screenshot at a size, checking the size and that the window is as
  it was.

## 11.45

**One click focuses a window and presses the button, the display may sleep, and the OS is told who the app is**
(upstream 7.79-7.81), on DIR.Lib 11.45 (a wrap capped by `WithMaxLines` can end in an ellipsis, a scrolled stack
reserves its scrollbar column, `FloatingPalette` backing, and a timed-out inspector operation frees its slot).

- `SDL_HINT_MOUSE_FOCUS_CLICKTHROUGH` is set to `"1"` before `SDL_Init`: SDL3 swallowed the mouse-down that
  activated an unfocused window, so every action from another window took two clicks. Opt out with
  `clickThroughOnFocus: false` on `SdlVulkanApp.Create`, `SdlVulkanWindow.Create` or `CreateTransparent`, for a canvas
  where a bare click is costly or irreversible.
- `SDL_HINT_VIDEO_ALLOW_SCREENSAVER` is set to `"1"`: SDL3 held the display on while any of its windows was open.
  `keepDisplayAwake: true` on the same creators keeps SDL's behaviour, and `SdlVulkanWindow.KeepDisplayAwake(bool)`
  switches it at runtime, process-wide.
- `SDL_SetAppMetadata` runs before `SDL_Init`, from an optional `SdlAppMetadata` (name, version, reverse-DNS
  identifier, creator, url) on every creator, so the taskbar groups the app's windows and Wayland/X11 get an
  `app_id`/`WM_CLASS`. With none passed, name and version come from the entry assembly; under NativeAOT there may be
  none, so an AOT app passes it explicitly.
- The test project takes `SDL3-CS.Native` (tests that read hints need SDL3 to load); the library still leaves the
  native library to the consuming app.

## 11.41

**On DIR.Lib 11.41, with SharpAstro.Fonts 1.16**: an OpenType font that carries a CFF but no `head` or `maxp`
loads, both derived from the CFF. PDF producers embed such wrappers (only `CFF ` and `cmap`) as a simple font's
`/FontFile3 /OpenType` program, and every one used to draw in a substitute face as unrelated characters. No source
change here.

## 11.40

**Disposing the renderer waits for the frames in flight, and `SDLVK_VALIDATION=1` validates a Release build**
(upstream 7.76-7.78), on DIR.Lib 11.40 (a multi-line text editor, the navigation strip, and a padded node and a
stack measuring their children in the room they are given).

- `VkRenderer.Dispose` destroyed its pipelines and font atlases at once, and every host disposes the renderer before
  the context, whose `vkDeviceWaitIdle` was the only drain, so a frame still on the GPU held pipelines being
  destroyed (`VUID-vkDestroyPipeline-pipeline-00765`). It now waits first with `TryWaitAllFramesIdle`: bounded,
  skipped on a GPU already known stuck, and on a timeout the objects are destroyed anyway. `RendererDisposeTests`
  pins it under the validation layer.
- `SDLVK_VALIDATION=1` alone now turns on the Khronos layer, the debug-utils messenger and (with
  `SDLVK_SYNC_VALIDATION=1`) synchronization validation in any build; it used to need a Debug build as well. Unset,
  nothing changes.
- Upstream 7.76's `SdlVulkan.Renderer.Debug` twin package is not taken: this fork publishes nothing, and every
  consumer builds it from source in its own configuration (see CLAUDE.md).

## 11.38

**Depth is allocated per target only once a mesh is drawn on it** (upstream 7.75, #146), on DIR.Lib 11.37
as before. This fork's line is numbered by DIR.Lib, so upstream's 7.75 is 11.38 here, not 7.75.

- Every render pass used to carry a depth attachment so `BeginMeshRegion`/`DrawMesh` could draw inline, and so
  every target paid for a depth image whether or not it ever drew a mesh. Where the device has no lazily allocated
  memory (a desktop GPU, lavapipe) that is as much as the multisample colour image: **16 bytes a pixel under 4x
  MSAA**, measured, on a swapchain, an offscreen target, every cached-layer slot and the thumbnail target alike.
- The render-pass shape now has a depth-less variant (`VulkanContext.RenderPassNoDepth`,
  `SingleSampleRenderPassNoDepth`), with a `VkPipelineSet` to match (no `Mesh` pipeline: it tests depth). **Every
  target starts on it, with no depth image**: the swapchain framebuffers with the damage load pass and the
  single-sample pass, the offscreen target, each cached-layer slot and the thumbnail capture. 2D output is
  pixel-identical on either shape.
- A target takes depth when a mesh asks, **per target**:
  - up front, `VulkanContext.RequireMeshDepth(MeshDepthTargets)` / `VkRenderer.RequireMeshDepth(...)` with
    `Main`, `CachedLayer`, `Thumbnail` (flags, `All`), and `CreateOffscreen(meshDepth: true)`; the first frame then
    draws its meshes; or
  - lazily: `BeginMeshRegion` on a depth-less pass returns false, draws nothing, and marks that target. The next
    `BeginFrame`/`BeginOffscreenFrame`, `BeginCachedLayerPass` (each slot on its own turn) or
    `BeginThumbnailCapturePass` gives it depth. `VkRenderer.TakeMeshDepthRedraw()` reports the refusal and
    `SdlEventLoop` redraws on it. A cached layer or thumbnail that was refused a mesh holds its picture without it
    until its consumer renders it again, so a consumer that draws meshes into one asks up front.
  - The shape then stays across resize and swapchain recreation.
- **Side-car pipelines must say which pass shape they target.** A pipeline is render-pass compatible with one
  shape only. Create it against `ctx.RenderPass` (depth) or `ctx.RenderPassNoDepth` (now public), or both, and bind
  the one matching `VkRenderer.CurrentPassHasDepth`.

## 11.37

**On DIR.Lib 11.37, and SDL's side mouse buttons arrive as `MouseButton.Back` and `MouseButton.Forward`**
(upstream 7.74). `SdlWindowView.ToMouseButton` maps SDL's X1 to `Back` and X2 to `Forward` on press and
release; they used to fall through to `Left`, so a back/forward click acted as a left click. The legacy
`OnMouseDown` / `OnMouseUp` callbacks still receive SDL's raw button byte. DIR.Lib 11.28 to 11.37 bring a
floating palette that declares its grip's drag, collapse and pointer claim; popovers that keep the pointer
and cursor to themselves; a Markdown document as a layout tree; table columns resized by dragging the
divider (fit on a double-click); a scroll stack's scrollbar taking thumb drags and track clicks, with a
wheel notch moving at most a third of the viewport; and SharpAstro.Fonts 1.15.

## 11.27

**On DIR.Lib 11.27**, with no change to the renderer itself (upstream SdlVulkan.Renderer has nothing
past 7.73). DIR.Lib 11.23 to 11.27 bring `RgbaImage(width, height, pixels)`, which adopts a decoded
buffer without copying it; a composite's own regions asked before its children's (`ChildrenUnderOwn`);
scroll bars in the host's colours; a Markdown parse 50 to 190 times faster on LALR.CC 4.11; math
rasterized 13 to 32 times faster once warm; and the math layout fixes of 11.23 to 11.26.

## 11.22

**Transparent windows, media controls, window sizing in design units, and the inspector's per-user
registry**, on DIR.Lib 11.22 and AppShell 1.2. Upstream's 7.65 to 7.73, taken together with DIR.Lib
11.18 to 11.22 (a split that drags itself, data views and context menus, a text leaf measured by its
line box, `Sizing.StarUpToContent`, the inspector registry).

- **A window can hide off the taskbar, and a caption double-click reaches the app** (upstream 7.65).
- **`FullscreenChanged`**, so a host can fill the screen with a web page's fullscreen (upstream 7.66).
- **A window sizes itself in design units and resizes where it stands** (upstream 7.68), and
  `SetMaximizable(false)` survives SDL rebuilding the window's style (7.67).
- **A window's own entry in the system's media controls** (upstream 7.69, Windows).
- **The inspector sidecar finds local instances through DIR.Lib's per-user registry** (upstream 7.70);
  LAN multicast is opt-in.
- **Transparent windows** (upstream 7.71 and 7.73): `SdlVulkanWindow.CreateTransparent` and
  `SdlVulkanApp.CreateTransparentWindow` take a swapchain with premultiplied alpha where the device offers
  one, Dozen on the same GPU where the native driver does not, and on Windows a layered window when
  neither can. `tools/TransparencyProbe` measures what a machine actually shows.
- **A web view that cannot take focus no longer takes the app down** (upstream 7.72).
- **`OnResize` carries the swapchain's extent, not the window's size.**
- The packages ship their XML docs.

Upstream's new non-gating Windows CI job is not taken: this fork's workflow is its own.

## 11.17

**A file dialog starts in the folder it was asked to, not the one above** (upstream 7.64). `SdlFileDialogs` gives
a start folder a trailing separator, which is how SDL tells a folder from a file; without one the Windows dialog
took the last component for a file name and opened the folder above it. Found by the PDF viewer's Ctrl+O, the
first real use, and checked there against the live dialog.

## 11.16

**Global hotkeys and the platform's file dialogs**, on DIR.Lib 11.17. Upstream's 7.62 and 7.63, taken
together with DIR.Lib 11.13 to 11.17 (tooltips, popover pointer claim, hover queries, a drag keeping its
cursor, `IFileDialogs`).

- **Global hotkeys** (upstream 7.62). `SdlVulkanWindow.TryRegisterGlobalHotKey(id, modifiers, key)` registers
  a combination that reaches the app from anywhere on the desktop, `UnregisterGlobalHotKey(id)` gives it
  back (so does disposing the window), and a press arrives as `SdlEventLoop.OnGlobalHotKey(id)` on the
  loop's thread; a host with its own SDL loop reads presses with `SdlVulkanWindow.IsGlobalHotKey(evt, out id)`.
  Windows only for now: elsewhere registration returns false. `tools/WebViewSmoke assert-hotkey` presses one
  for real with `SendInput`.
- **`SdlFileDialogs`** (upstream 7.63) implements DIR.Lib 11.17's `IFileDialogs` over SDL's dialogs: `new
  SdlFileDialogs(window)`, then `OpenAsync`, `SaveAsync` or `OpenFolderAsync` with a title, filters, a start
  folder, a suggested save name and, for open, many files. The call returns at once and the task completes on
  the event loop's thread (`SdlEventLoop` delivers the answer itself; a host with its own loop passes the
  event to `SdlFileDialogs.TryDeliver(evt)`). A cancelled token completes the task as cancelled and drops the
  dialog's late answer. A save path is given the filter's extension when the user typed none.
  `tools/WebViewSmoke assert-filedialog` shows the real thing (Windows; SKIPs elsewhere).
- **DIR.Lib 11.17**, which the submodule now pins: the tooltip painter (`Layout.Builder.Tooltip`), a popover's
  pointer claim, hover queries for hand-painted chrome, a drag keeping the cursor it began with, and
  `IFileDialogs` with its request, result and filter types.

## 11.15

**Text can be laid out once and drawn every frame from a persistent buffer**, on DIR.Lib 11.12. Upstream's
7.61.

- **`LayoutSdfGlyph`** lays a glyph out once, in the caller's own space, as a 48-byte instance, and
  **`DrawPersistentSdfGlyphs`** draws a range of them at an origin and scale through a new instanced
  pipeline (`sdfinst`), built in both pipeline sets so it draws in a single-sampled main pass too. Each
  glyph takes its coverage path and antialiasing band from its own size times the scale, so one draw holds
  any mix of sizes and one layout serves every zoom.
- **`SdfPageStamp`** says when to lay out again (DIR.Lib 11.12's page stamps), and **`UsesLargeSdfTier`**
  is the batch path's tier rule.
- The viewer's page text is built on it (#382 step 2): Werkplan's text went from 12.3 to 0.68 ms of CPU a
  redraw, and its GPU from 52.9 to 37.0 ms.

## 11.14

**DIR.Lib 11.11: a scrolled list follows its keyboard cursor, and reaches its end.** No renderer
change. In a list declared `WithScroll`, the arrows step onto rows the viewport clips and bring the row
they land on into view; a padded list scrolls far enough to show its last row whole; a wheel notch moves
three rows rather than three pixels. The viewer's layer, bookmark and comment cards all stopped the
cursor on a half-cut last row (SharpAstro/DIR.Lib#107).

## 11.13

**A frame's main pass can run single-sampled, and lines antialias in the shader**, on DIR.Lib 11.10.
Upstream's 7.60.

- **`VkRenderer.SingleSampleMainPass`** runs the next main pass at one sample on a device that
  multisamples, decided per frame as late as `OnPreRenderPass`. For a frame that only blits the
  viewer's cached content layer (antialiased in its own 4x pass, which is untouched) and draws chrome:
  an idle frame on Werkplan maximised went from 3.16 to 2.29 ms of GPU on the Adreno X1-85. The device
  gets a single-sample render pass, the context single-sample framebuffers and depth for the swapchain
  and the offscreen target, and the renderer a second pipeline set, about 50 ms of driver compile built
  off the render thread (`SingleSampleMainPassReady`). A single-sampled frame can take the damage
  path's partial repaint, which a multisampled one cannot.
- **`DrawLine` and the polylines** go through the rounded-box pipeline's distance-field coverage
  instead of flat triangles, so they come out the same at any sample count.
- **DIR.Lib 11.10** paints the pan icon's heads as pixel strips, the one mark that was triangles. With
  both, the viewer's whole window comes out within 2/255 of the 4x frame.

## 11.12

**A frame that outgrows the vertex ring keeps its draws, and frames are timed whole**, still on DIR.Lib
11.9. Upstream's 7.57 to 7.59.

- **The ring grows mid-frame.** The ring used to grow only at the next frame start, and the frame that
  ran out was presented without its late draws. On the viewer's first draw of a dense sheet (98,425
  glyphs into a 16 MB ring) that was a frame with no page on it, a flicker a reader reported. The slot a
  frame runs out in now moves to a bigger buffer there and then; the old one is freed through
  `DeferDestroy` once the frame has retired, and the bitmap glyph batch draws the part of its range left
  in it. `VertexRingGrownMidFrame` counts the moves.
- **The consumer's hooks are timed.** `VkRenderer.LastPreFlushMs` and `LastPreRenderPassMs` are the CPU
  time the last `BeginFrame` spent in them, which is where the viewer draws its cached content layer.
  `frame.slow` reports them as `hooks`, where they used to read as `begin`, the GPU. `SDLVK_FRAME_LOG=1`
  logs every frame drawn, in every build, with the GPU time and sections of the latest frame to complete,
  and every cached-layer pass is its own GPU section (`CachedLayerGpuSection`), recorded outside the pass.
- **Upstream's window and web view additions** (7.57, 7.58): `SdlVulkanWindow.IsActive`,
  `SetMaximizable`, `SetMinimumSize`, `TryGetUsableDisplayBounds`; `INativeWebView` document-start
  scripts, a persistent profile folder and DevTools Protocol calls. The viewer uses none of them.

## 11.11

**`MeasureText` remembers what it measured**, on DIR.Lib 11.9. Upstream's 7.56. A measurement runs the
whole shaper and resolves every glyph, and chrome measures the same strings every frame it paints: the
viewer's sidebar fitting its page labels, the tab strip fitting its titles, both re-measuring as they trim
to an ellipsis. Results are now cached by font, size and text, looked up from the span without
allocating. Only complete measurements are kept; the cache is dropped when `TextShaper` is replaced and
cleared at 4,096 entries. Fitting twelve overflowing page labels went from 1.90-1.94 ms to 0.08-0.09 ms per
frame. DIR.Lib 11.9 stops hashing a glyph's font path on every SDF lookup, which halves the viewer's
text draw (16.7-17.0 to 8.2-8.3 ms on a 98,425-glyph sheet).

## 11.10

**The stroke shader draws round caps**, still on DIR.Lib 11.8. Upstream's 7.55.
`DrawPersistentStrokes(..., roundCaps: true)` gives each segment a half-disc fan of `StrokeRoundCapTriangles`
(8) triangles at each end, built in `stroke.vert` from the vertex index alone: 54 vertices an instance instead
of 6, and nothing stored. Segments meeting at a point both cap it, which covers a round join, and a
zero-length segment is a disc. Without the flag the draw is the quad it always was. The viewer drops its
tessellated cap and join wedges for opaque round-capped, round-joined strokes on the strength of it: on one
CAD sheet they were 498 MB of a 518 MB upload. Additive; `StrokeRoundCapRenderTests` covers it.

## 11.9

**A thumbnail capture completes on an offscreen context**, still on DIR.Lib 11.8. Upstream's 7.54.
`BeginOffscreenFrame` mirrors the swapchain `BeginFrame`'s contract after its fence wait but never snapshotted
a recorded capture, so offscreen one was recorded and never came back: `ThumbnailCaptureBusy` stayed true and
no later capture could start. One call, where the swapchain path makes it; `OffscreenThumbnailCaptureTests`
fails without it. The viewer needed it to test its own capture logic headlessly.

## 11.8

**A host can keep running after its GPU is declared wedged, and `OnLoopIteration` is public**, on DIR.Lib 11.8.
Upstream's 7.49 and 7.50, the two releases 11.4 skipped when it took 7.51 ahead of them. Additive.

- **`SdlWindowView.IsGpuWedged`**, true once `OnGpuWedged` fires and never cleared. The loop then treats that
  window as inert: no render, no swapchain resize, no recovery poll, while its events are still dispatched, so
  `Run` can be called again and the window stays movable and closable.
- **Every path that gives up on the device now tells the host.** A recovery task that faulted, and a recovery
  that threw while starting, used to stop the loop without firing `OnGpuWedged`, which a host could only read as
  the user quitting. All six terminal paths go through one hand-off; for the viewer, whose handler restarts it
  in a successor process, those two paths now restart where they used to stop.
- **The single-window loop forwards `OnGpuWedged` and `IsGpuWedged`**, as it already forwarded `OnRenderDegraded`.
- **`SdlEventLoop.OnLoopIteration` is public in every configuration**: it fires every loop iteration whether or
  not anything was drawn, so it is proof of life for a host that must tell something else it is not frozen. It
  was DEBUG-only and internal. `OnPostFrame`'s summary no longer claims to run every iteration.
- DEBUG: the inspector's screenshot answers at once, with an error, on a wedged window.

DIR.Lib 11.8 adds `PixelWidgetBase.InterfaceScale`, a widget's own scale over the window's DPI; nothing here
uses it.

## 11.7

**A text field can be a password field**, on DIR.Lib 11.7: `TextInputState.IsMasked` draws the value as bullets,
measures the bullets for the caret and clicks, keeps the value off the clipboard, and takes the whole value for
word motions. Nothing in the renderer changes; the viewer's password prompt is the first field to use it.

## 11.6

**CFF and Type 1 text keeps its hairlines, and all text draws at pdfium's weight**, on DIR.Lib 11.6.

DIR.Lib 11.6 takes SharpAstro.Fonts 1.13, which fixes the MTSDF of every CFF or Type 1 glyph with a counter
(a, e, o, d, ...). Its generator read contour windings as TrueType's, so each outer edge of those glyphs drew
about half a texel inside the outline; at reading size the top of a Times `a` drew with a gap in it whatever
the shader did. The `.sdfg` disk cache moves to format 7, so the thin fields are not served from disk.

That also corrects 11.5, whose 0.1 px edge shift was calibrated against an "11% lighter than pdfium" measured
on a Type 1 paper: most of that gap was the thin glyphs. With correct fields 0.1 px drew 3-13% heavier than
pdfium, and TrueType text, which never had the bug, 3-7% heavier. Both text shaders now shift the edge
0.025 px, which puts whole-page ink within 0.6% of pdfium's at 150-300 dpi on a Type 1 paper and on TrueType
documents (one page -1.8%). The arch of that `a` at 29 px/em now reads 116 96 140 130 across its top row,
against pdfium's 126 64 105 90 and 11.5's 126 151 222 226. The two-sample design and its cost are unchanged.

## 11.5

**MTSDF text at pdfium's weight, for about half 11.4's cost**, still on DIR.Lib 11.3. Upstream's 7.52, taken
ahead of the rest of upstream's 7.49-7.52 like 11.4 was.

11.4 drew text at exact area coverage, which kept thin strokes but turned out about 11% lighter than pdfium (and
so DB PDF), which draws small text heavier than its outlines. Both text shaders now shift the edge 0.1 px
outward, bringing the ink to within 2-3% of pdfium's at 150-300 dpi at no cost, and small text takes two
samples a pixel on a diagonal instead of four: a page of reading-size text takes 1.21 ms of GPU a frame against
1.46 with four and 0.82 before 11.4 (Adreno X1-85, 1802×2332). The `sdfEdge` push constant is now one screen
pixel in field units (`VkSdfFontAtlas.FieldUnitsPerPixel`, replacing `SdfEdgeConstant`). The thin-stroke test
moves to 9 px/em, where one sample scores 0.38 and two 0.95.

11.4's entry says the large-text pipeline is separate because a branch inside one shader kept the four-sample
cost. That was measured on a page below the threshold, where the branch was never taken; the claim is unproven,
and the separate pipeline stands on its own measurement.

## 11.4

**MTSDF text keeps strokes thinner than a pixel**, still on DIR.Lib 11.3. Upstream's 7.51, taken ahead
of the rest of 7.49-7.51 because the viewer needs it now; the next sync round finds it already here.

`sdf.frag` took a pixel's coverage from one sample of the distance field at its centre, blended over half
a pixel, and across a stroke thinner than a pixel two neighbouring centres can both fall just outside it.
The viewer drew an arXiv paper's Times `a` at reading size (29 px/em) without the hairline top of its
bowl, and thinned `n`, `e` and `o`. The shader now averages four samples on a rotated grid inside the
pixel, each over a quarter pixel; the `sdfEdge` push constant carries that per-sample band
(`VkSdfFontAtlas.SampleHalfBand`, clamped at 0.45). Every sample is clamped to half a texel inside the
glyph's own atlas cell, which a new `sdf.vert` passes as a flat attribute, so **an SDF vertex is 32 bytes,
not 16**. The space around a cell holds whatever the page held before (the atlas never clears a page),
and upstream's CI caught samples that strayed there picking up an earlier test's glyphs.
Against exact area coverage: mean error 0.032 to 0.012, worst pixel 0.63 to 0.28. The new
`MtsdfTextRenderTests` case draws hyphens at eight sub-pixel phases, whose ink varied 0.16 to 5.82 px²
with the phase alone and now varies 3.07 to 3.32. Text of 64 px/em and up, where one sample is as good
as four, draws through a one-sample pipeline of its own (`SdfLargePipeline`, `sdflarge.frag`) and costs
what it did. At reading size (29 px/em) a page of text costs about 0.6-1 ms more GPU a frame (Adreno
X1-85, 1802×2332), and an SDF vertex is twice the bytes it was.

## 11.3

**Work recorded into a frame that never reaches the queue is recorded again, every wait in a frame is
bounded, and a GPU wedge can be faked on demand**, on DIR.Lib 11.3. Upstream's 7.48, taken whole.

- **Nothing recorded into a dropped frame is lost.** Glyph-atlas flushes, deferred texture uploads and a
  cached-layer pass advanced their bookkeeping when RECORDED, so a frame the driver refused, one whose
  submit failed, one recovery discarded or one begun and never ended took the work with it and nothing
  uploaded it again: a notification written during a rejected-submit storm lost every letter first drawn
  then. `VulkanContext.OnFrameDropped(cmd, rollback)` registers the undo, run exactly when the frame does
  not reach the queue (DIR.Lib 11.2's `SdfFontAtlas.RequeueUpload` for the atlases). A swapchain image
  whose frame was dropped repaints in full.
- **No unbounded wait on the render thread.** `ExecuteOneShot` waits on a fence for at most 5 s and then
  marks the device stuck and throws `VkException(Timeout)`; the swapchain acquire waits 500 ms; the
  mid-frame recovery runs on the sacrificial task, as the fence-stall recovery does. A device that keeps
  refusing work (eight `VK_ERROR_INITIALIZATION_FAILED` recoveries with no clean frame, over 5 s) is
  declared dead and handed to `OnGpuWedged`.
- **`VulkanContext.QueueTextureUpload(texture)`** records a deferred texture's upload at the start of the
  next frame, for a texture made where a one-shot would block or submit mid-frame.
- **A GPU wedge can be faked (DEBUG).** `GpuFaultInjection` on `VulkanDevice.FaultInjection` answers
  submits with a rejected submit or a lost device instead of submitting; the inspector's `gpu_fault` arms
  it in a live app. Compiled out of Release.
- **DIR.Lib 11.3**: `ManagedFontRasterizer.TryDrawGlyphOutline`, a glyph's outline from an SFNT or an
  embedded Type 1 face, for a vector consumer (the viewer's print path). 11.1's declared ButtonGroup,
  Checkbox and DoubleClickable come with it.

## 11.0

**Every frame's GPU time is measured, and a window renders at most once per display refresh**, on
DIR.Lib 11.0. Upstream's 7.47, taken whole. Both came out of the same wedge: every GPU wedge on record
was the OS resetting the process's GPU context after one submission ran past the Windows GPU timeout,
2 s by default (LiveKernelEvent 141), and nothing logged could say what ran long.

- **GPU frame timing.** Each frame is bracketed with timestamp queries outside the render pass and
  read back once its fence has been waited, so the readback never stalls. `LastGpuFrameMs`,
  `PeakGpuFrameMs`, `SlowGpuFrames`, and `LastGpuSections` from `BeginGpuSection`/`EndGpuSection`;
  a frame over `SlowGpuFrameBudgetMs` (250 ms) is logged as event 208 with its sections. Sections
  are accurate on an immediate-mode GPU and only a hint on a tiler, which may bin the whole pass.
- **Frame pacing.** The loop drew a frame per redraw request, and the swapchain prefers Mailbox,
  which never waits for vblank, so a surface asking for a redraw on every pointer move drew at the
  mouse's report rate. Each clean frame now sets the window's next due time one display refresh
  (read from SDL, re-read once a second) after the frame started; requests before then fold into
  that frame, and the loop waits for exactly the time until it is due rather than spinning.
- **Inspector.** `frame_stats` reports `framesBegun` (sample twice for a frame rate) and the GPU
  timing; `move` takes `mods`, carried on every motion event.
- **A pointer move carries the keyboard's modifiers** (DIR.Lib 11.0's `MouseMove.Modifiers`) on
  `OnPointerInput`, read as a press already read them. `OnMouseMove` keeps its `(x, y)` shape.
- **Breaking only through DIR.Lib 11.0**: `PixelWidgetBase.FrameCount` is gone for `CaretPhase`, and
  `TextInputRenderer.Render` takes `caretVisible`. See DIR.Lib's `MIGRATION.md`.
- **A text field no longer crashes the paint after Backspace at a collapsed anchor.** The pinned DIR.Lib
  carries the fix ahead of upstream: a drag that ended where it began left the selection anchor on the
  caret, Backspace moved the caret off it, and the resulting selection ran past the end of the text.

## 10.4

**An ellipse can be drawn at any affine placement, anti-aliased, with a pixel-width stroke, and a
page of them in one call.** The primitive could only be drawn upright, one at a time, with a hard
edge; all three limits are gone, and the shape itself now lives on the abstraction.

- **Rotated and sheared ellipses are DIR.Lib 10.4's shape, overridden here.** `FillEllipse` and
  `DrawEllipse` take the four corners of a parallelogram — the images of local `(-1,-1)`,
  `(+1,-1)`, `(+1,+1)`, `(-1,+1)` — or a centre plus two semi-axis vectors. Declaring them on
  `Renderer<TSurface>` rather than on `VkRenderer` is what makes them reachable from a CPU surface
  as well, for the reason `DrawTriangles` already records in its own documentation; this repo
  supplies the one-draw override of the two virtuals and inherits the convenience forms.
- **The shader is the pixel-distance rule the base declares, evaluated with the GPU's gradient.**
  `ellipse.frag` and `ellipseinst.frag` take `r = |local|` and divide `r - 1` by the length of
  `(dFdx(r), dFdy(r))`, which is a signed distance in PIXELS at any rotation, scale or shear; a fill
  covers `clamp(0.5 - d, 0, 1)` and a stroke of width `w` covers `clamp(0.5 + w/2 - |d|, 0, 1)`. So
  the edge is anti-aliased, and a stroke is the same pixel width at every point of every ellipse.
  The quad is padded by `w/2 + 1` px along each axis so the rim has somewhere to land, and the
  single-discard shape is kept for the llvmpipe reason `ellipse.frag` records.
- **The rect ring converts nothing any more.** `DrawEllipseOutline(rect, ..)` derived a local hole
  fraction from the LONGER semi-axis where another backend derived its own from the SHORTER, so one
  call drew two different rings. Both now expand the rect through DIR.Lib's one
  `Renderer.EllipseCorners` and hand the stroke to the shader as the pixel width it already was.
- **`EllipseInstancedPipeline` is the bulk form.** One draw per ellipse is right for chrome — a few
  dots and swatches a frame — and wrong for a drawing full of circles or a marker overlay. One
  instance carries its centre, both semi-axis vectors, its stroke width in pixels (0 fills) and its
  colour in 44 bytes, and the quad's six vertices come from `gl_VertexIndex` exactly as the stroke
  pipeline already does it, so there is no per-vertex binding at all; `DrawEllipseInstances` issues
  one `vkCmdDraw` for the lot. Colour and stroke moving from the push block to the instance is what
  makes this a second pipeline rather than a second entry point on the first, since the fragment
  shader has to be built for it; the rule it evaluates is the same one.

**A device that rejects every submit is reported, not counted as healthy.** A rejected
`vkQueueSubmit` (`ErrorInitializationFailed`, the Adreno driver's answer) was absorbed as one dropped
frame — right for the two-frame transient it was measured on in August, wrong for what happened on
2026-09-22: every frame rejected for minutes, no exception thrown, each one counted by the event loop
as a clean frame, so no recovery was ever attempted and the window froze on its last frame over a
process that was otherwise alive and still changing state under the clicks. `VulkanContext.LastFrameSubmitted`
now tells the loop a dropped frame from a drawn one, so it neither ends a recovery storm nor stops
asking for a frame, and `RejectedSubmitStreakLimit` (three) consecutive rejections throw the driver's
own result, which puts the device through the mid-frame recovery, the backoff and the host's
load-shed callback like any other mid-frame failure. What it does NOT do, and what remains open, is
recreate the device: one that stays dead across recoveries still leaves the window frozen on its last
frame, which is the least bad outcome available to a renderer that does not own the host's GPU
resources.

**Takes DIR.Lib 10.4**, the release that declares the shape and states the rule, so the submodule pin
moves with it. The number matches because this repo tracks DIR.Lib's.

Fourteen ellipse tests, all running on the GPU rather than skipping, and the ones that matter measure
rather than probe: a 2:1 ellipse stroked 3 px reads 3 px across the major axis AND the minor (the
hole fraction this replaces read 1.5 across the minor), an edge pixel the boundary crosses just past
its centre reads a fraction where the single-discard shader read 0 or 255 and nothing between, and
one instance matches the single-draw path to one level of one channel, for a fill and for a stroke.
The rotation case is at 45 degrees on purpose: a right-angle turn is only a swap of width and height,
so a bounding-box implementation would pass it, while at 45 degrees that bounding box is a circle
covering two probes the real ellipse rejects — and a second test asserts the circle does cover them.
Full suite 74 passed, 3 skipped (validation-layer, ubuntu-only), 0 failed.

## 10.3

**Atlas uploads obey the queue's `minImageTransferGranularity`.** Both font atlases flushed their
dirty rectangle with `vkCmdCopyBufferToImage` regardless of what the queue family allows, which is
legal only at granularity (1,1,1) — every desktop driver, hence years without a symptom. A queue
reporting **(0,0,0)** takes whole subresources only, and Mesa's `dzn` (Vulkan over D3D12, the only
hardware Vulkan a WSL guest can reach) reports exactly that: Khronos validation flagged every glyph
flush as `VUID-vkCmdCopyBufferToImage-imageOffset-07738`, and the undefined behaviour showed up as
intermittent heap corruption at teardown. `VulkanDevice` now reads the granularity once at device
creation (`MinImageTransferGranularity`, exposed on `VulkanContext` too), and
`ImageTransferGranularity.Snap` widens a dirty rect to something the queue accepts: untouched at
(1,1,1), the whole subresource at (0,0,0), and rounded out to a multiple otherwise, clamped at the
image edge, which the spec permits. The snap happens before the staging copy, so the bytes uploaded
are the bytes the copy region claims, and the result always CONTAINS the dirty rect — a narrower one
would leave stale texels and draw the previous glyph. `VkTexture` needed no change; it already
copies whole images. Measured on dzn: seven validation errors a run before, none after.

## 10.2

**Takes DIR.Lib 10.2**, the drawboard fork's take of upstream 10.1 plus the fork's own 10.2: the 10.0
cuts (`IPixelWidget.HitTestAndDispatch`, `IKeyboardClaimant`, `RenderDropdownMenu`,
`HitResult.SliderHit(int)`, `LayoutInspection`, the public `TextInputState.Activate`/`Deactivate`),
9.4's floated wraps, 9.5's tab chords, 10.1's faded colour glyphs -- and 10.2's popover triggers
(`Node.Opens`, `PopoverGroup`) and tab presses (`TabItem.OnPress`/`OnClose`, `TabBar.OnNewTab`), which
were written for the viewer this fork ships in and go upstream from here.

Exactly one cut reaches this library, and it is DEBUG-only, taken as upstream's 7.43 took it:
`describe_ui` reports a slider's VALUE (from `SliderStateHit`) where it used to report an index into a
parallel array the consumer no longer keeps. `dotnet build -c Release` could not have caught it --
`DebugInspector` is inside `#if DEBUG`, so the build the package is made from never compiles the line.

The number jumps from 9.4 to 10.2 because this repo tracks DIR.Lib's, and DIR.Lib went to 10 across a
breaking release. A rebuild against a breaking dependency is still a rebuild; nothing this package
exposes changed shape.

## 9.4

**Takes DIR.Lib 9.3**, the drawboard fork's take of upstream 9.2 and 9.3: the `InputRouter` wave
(press / drag capture, tooltips, disabled nodes, declared shortcuts, scroll targets, grid column
sizing, sliders, selectable text) and the dropdown node with keyboard navigation of a declared menu.
Nothing in this repo changed for it; the rebuild is what upstream's 7.40 was, and it is mandatory for
the same reason upstream gave: the engine's records reach consumers through this package, so a
consumer on 9.1 and a renderer on 9.3 disagree about their shapes.

The number: 9.2 and 9.3 here were this fork's own releases on DIR.Lib 9.1 (the memory budget, the
growing vertex ring), so "tracks DIR.Lib's number" has slipped by one. From here the DIR.Lib pin and
this version move together again unless a fork-only release intervenes, and the entry says so when
one does.

## 9.3

**The per-frame vertex ring grows on demand instead of dropping draws**, taken from upstream 7.41.
`vertexBufferSize` was a fixed allocation per frame in flight, committed at startup for every window
whatever it turned out to draw, and a frame that needed more silently lost its remaining draws. The
viewer therefore asked for the worst case up front — 256 MB a slot, 512 MB of host-visible mapped
memory before a document was open, which on an integrated GPU is system RAM. A frame that runs out
now records what the whole frame needed and the slot grows at the start of its next frame, once its
fence has retired; the two slots grow a frame apart; `SdlEventLoop` re-arms the redraw so the next
frame paints what the overflowing one could not; capped at `VertexRingMaxBytes` (512 MB a slot).
`VertexRingPeakBytes`, `VertexRingCapacityBytes`, `VertexRingOverflowFrames` and
`VertexRingOverflowed` are the telemetry to size an initial ring from, and `frame_stats` in the
inspector reports the first three.

DIR.Lib stays at 9.1, as in 9.2.

## 9.2

**The device reports its memory BUDGET, not just its heap capacity.** `VulkanDevice.TryGetDeviceMemoryBudget`
and `MemoryBudgetAvailable`, over `VK_EXT_memory_budget`, taken from upstream 7.39. Every residency rule
a consumer could write until now reasoned about `vkGetPhysicalDeviceMemoryProperties`, which reports
how large a heap IS; on a unified-memory GPU that is all of system RAM, and it reads "plenty" at the
exact moment the machine has begun paging. The budget is what the driver will actually let this
process have right now, and the usage beside it is what it already holds. One device-local heap is
reported — the one this process uses most, or the largest before anything is allocated — because
summing heaps overcounts on a unified-memory device (an Adreno here reports a 7,989 MB heap and a
4,095 MB one, together more than the machine has), and least-headroom picks the heap nothing
allocates from.

**The instance asks the loader for Vulkan 1.1, and chained queries answer.** `VkInstanceCreateInfo`
carried no `pApplicationInfo`, so the instance was Vulkan 1.0 by spec and every core-1.1 `*2` query
answered through the 1.0 entry point: base struct filled, `pNext` chain silently ignored. Every
chained physical-device query in this renderer was returning zeroes — `VkPhysicalDeviceDriverProperties`
reported an empty driver name until the instance asked for 1.1. `SdlVulkanWindow.InstanceApiVersion()`
asks `vkEnumerateInstanceVersion` and caps at 1.1; the offscreen test fixture asks for the same, so the
tests cannot disagree with the renderer they test. Also from upstream: the pinch reference distance is
named for what it is (`PinchRefDist`, re-based every dispatch) rather than for its first value.

DIR.Lib stays at 9.1. This is a take of upstream's renderer changes alone; the DIR.Lib 9.2/9.3 line
(the input router, the dropdown node) is a separate round.

## 9.1

**Takes DIR.Lib 9.1, where a pointer can reach the caret.** A text field has had a full selection
model since it was written and no way to drive any of it with a mouse, because nothing mapped a
position to a character — so a click could focus a box and nothing more. Nothing in this repo
changed for it; the field is DIR.Lib's and the hosts that paint one get the behaviour by rebuilding.

**Central package management moved up to `src/`**, matching upstream, and it closes more than it
looks like. The file used to sit at `src/SdlVulkan.Renderer/`, which put the test, inspector and
webview projects outside its scope — so each carried
`ManagePackageVersionsCentrally=false` and pinned its packages inline, guarding against inheriting
the CPM of whatever repo this fork is checked out *inside* (the viewer's, through the submodule
layout). Three opt-outs against one hazard; one file in the right place removes the hazard, and the
three projects take their versions from here now. `tools/HdrProbe` opts out deliberately and still
does — it is outside `src/` altogether and pins inline for exactly the reason those three used to.

**The inspector's screenshot tool hands the PNG over as bytes.** MCP SDK 2.2.0 makes
`ImageContentBlock.FromBytes` do the right thing, which retires this fork's manual base64 round-trip
— that workaround existed because assigning raw bytes to `Data` used to put them on the wire as the
`data` string and fail the client's base64 validation.

**`tools/HdrProbe` arrives from upstream**: one question, per connected display — can this machine
present HDR through SDL3 + Vulkan? `--show` puts scRGB patches above SDR white on the panel, which is
the only thing that can judge them (a screenshot clips at 1.0). Not part of the solution or the
package build. The README's platform table now records what it measured on Windows ARM64: HDR from
Adreno driver 31.0.170.0, while the OEM-channel 31.0.137.0 offered no `VK_EXT_swapchain_colorspace`
at all.

**Android's two long-standing blockers are cleared** by `SDL3-CS.Android` 3.4.16, taken with
upstream's README account of it: the mismatched Java-bridge/native pair that failed SDL's runtime
version check at launch, and the `libSDL3.so` that was not 16 KB page-aligned — a hard Google Play
requirement, and not fixable downstream. The android TFM here remains opt-in.

## 9.0

Takes DIR.Lib 9.0, which is a BREAKING release. No renderer source here references the affected
APIs, so nothing in this repo changed — but a consumer's code does, and the major moves with the
dependency rather than hiding a break behind a minor.

What breaks is `float dpiScale` becoming `DesignScale`, a `(float X, float Y)` pair of surface units
per design unit, on `ListScrollController.SetExtent`, `TapOrDragGesture.Arm` (whose `slopPx` is
renamed `slopDesignUnits`, having never been pixels), `FloatingPalette`'s offset methods, and the
`dpiScale:` argument of `RenderLayout` / `ArrangeLayout` / `PaintLayout` / `DrawTrackSlider`. Each of
those had been keeping a private copy of a number the measure context already owned, and a single
scalar asserts that a design unit is square — true on a pixel surface, false on a terminal cell.
`WindowUiSettings.DpiScale` and `PixelWidgetBase.DpiScale` are unchanged: a host still sets one
number, and only what components pass to each other moved. DIR.Lib's own `MIGRATION.md` carries the
port recipe.

Also in 9.0: the software renderer applies `ContentTransform`, so a CPU surface honours the same
content-to-device mapping the GPU one does.

## 8.20

Takes DIR.Lib 8.20: a list a layout tree declares is navigable from the keyboard.

A row that states `ListItemHit(list, index)` for its click binding is now reachable by the arrows and
actionable by Enter on that alone — `PixelWidgetBase.ListCursor` resolves against the regions the last
paint registered, and `Layout.Node.FocusBackground` (`.BgFocus`) lights it beside the hover fill it
mirrors. A row that is not clickable registers no region and so cannot be reached, which removes the
"can this row be acted on" predicate every list used to keep beside itself.

Nothing in this repo changes.
## 8.19

Takes DIR.Lib 8.19: a palette dropped on a different edge keeps where along that edge it was dropped.

8.18's `SnapOnRelease` carried `OffsetAlong` across the change, and the offsets mean different axes on
either side of it — floating, along is X; pinned to a side, along is Y — so a palette dragged from the
right edge to the left had its X read as a distance down the left edge, was clamped back to the top,
and the drop looked ignored. Both offsets are re-derived from the panel's rect now, and `Unpin` does
the same conversion for the grip press that lifts a panel off its edge.

Nothing in this repo changes.
## 8.18

Takes DIR.Lib 8.18, where `FloatingPalette` learns the two things a palette the reader can re-dock
needs: which edge it is on, and a placement it can hand a consumer to store.

`Side` is state rather than a `Build` argument, since a drag changes it, and null is the free-floating
state a drag passes through; `SnapOnRelease` takes the edge a panel was released near; `DragTo` and
`PressGrip` move in both axes; and `PalettePlacement` is the whole placement as one invariant-culture
token. Nothing in this repo changes — it is a dependency bump, and every DIR.Lib addition is an
overload or a defaulted property.

Also carries DIR.Lib 8.17's SharpAstro.Fonts 1.12, which bounds the TrueType hinting interpreter's
CALL nesting so a font whose hint function calls itself abandons the glyph program instead of
exhausting the machine stack — not a rendering difference, a crash that could not be caught.
## 8.17

**BREAKING: `OnKeyDown` takes the DIR.Lib event, not the `(key, modifiers)` pair**, and there is a new
`OnKeyUp` beside it. Both come down from upstream, on `SdlWindowView` and forwarded by `SdlEventLoop`.

A key press carries a third fact no consumer can recover on its own: whether the OS is auto-repeating a
key still held (`InputEvent.KeyDown.Repeat`, DIR.Lib 8.14). SDL sends a held key as a stream of KeyDown
events, so a key bound to a TOGGLE flips at the repeat rate for as long as it is down, while a key bound
to a STEP wants every one of them — which is what auto-repeat is for. The flag rides along and is never
filtered here, because only the host can tell the two events apart and only the consumer knows which of
the two it is. Migration is one line per consumer: `(key, mod) =>` becomes `e =>` with `e.Key` and
`e.Modifiers`, which is the shape every consumer was already rebuilding by hand before handing it to a
widget, and what the pointer side has always done.

`OnKeyUp` is the release half, for a binding whose meaning is "while held" rather than "on press". It is
dispatched only when a host actually sets it, since the vast majority of bindings are press-triggered and
a redraw per release would be work for nothing. **A release is not guaranteed** — SDL delivers no key-up
when the window loses focus mid-hold — so a consumer must treat "held" as a state it can be talked out
of, and the safe shape is for the release to RESTORE something, never to be the only way out of a state
that keeps running invisibly.

DIR.Lib moves to 8.14 with them, which also brings a text-input fix: a selection highlight is painted
UNDER the glyphs rather than over them, so a field that opens with its contents selected no longer reads
as an empty box with a coloured block in it.

## 8.16

**Every render pass carries a depth attachment, and a mesh is drawn inline in the frame.** 8.15's
scene target rendered depth-tested content into a single-sample offscreen image of its own and
composited it as a textured quad — an intermediate, with its own pass, its own pipelines, and no MSAA.
Now the shared render pass has a depth attachment, and so does every pass compatible with it (the
damage load pass, the offscreen target, the cached layer, the thumbnail capture): `VulkanDevice.
CreateCompatibleRenderPass` builds them all in one shape — colour (0), depth (1), resolve (2 under
MSAA) with the shared dependency pair — so the pre-baked pipelines bind into all of them, and what
used to be five hand-kept copies of that shape is one function. `VulkanContext.Depth.cs` owns a depth
image per render target (transient, never stored, never sampled; on a tiler it need not be allocated
at all) and the framebuffer and clear-value helpers that follow the attachment order.

`VkRenderer.BeginMeshRegion(x, y, w, h)` / `DrawMesh` / `EndMeshRegion` replace `EnsureSceneTargets`
/ `BeginScene` / `DrawMesh` / `EndScene` and the whole `SceneTarget*` surface. A region clears the
depth under its rect (so two models on one frame never test against each other), clips to it, and
maps the meshes' clip space onto it — folded into the matrix rather than set as a viewport, so a rect
half off the frame is an ordinary case. Inside the region depth decides; outside it the frame is
painter's-order as before, because every 2D pipeline now states a depth-stencil state that tests
nothing — which is what a pass with a depth attachment requires of every pipeline created against it,
and what a side-car pipeline must now supply too (see CLAUDE.md). The mesh pipeline lives in
`VkPipelineSet.Mesh`, created against the device pass at the device's sample count, so a model's
edges are antialiased by the same MSAA as the strokes around it. The mesh SPIR-V is unchanged; the
bake manifest is refreshed for a comment.

Two render-area corrections fell out of tracking the paintable region per pass: an offscreen frame
never set it, so a clip popped to empty mid-frame reset the scissor to an empty rect; and a cached
layer or thumbnail pass inherited the previous swapchain frame's region rather than its own.

**Transient attachments take lazily allocated memory where the device offers it**
(`VulkanDevice.FindTransientMemoryType`): the new depth image and the multisample colour images, which
already carried `TransientAttachment` usage but still asked for plain device-local memory. On a tiler
they are kept in tile memory and never backed at all; a desktop GPU has no such type and takes
device-local as before. Found the expensive way: at 300 dpi under 4x MSAA a large sheet's offscreen
target is 16 bytes a pixel per transient image, the depth doubled it, and a shared-memory Adreno refused
the second gigabyte. `TransientMemoryTests` asserts the choice on a device that offers the type.

`MeshRegionDepthTests` replaces `SceneTargetDepthTests`: geometry beats draw order inside a region,
painter's order holds against it, each region's depth is its own, the rect places and confines the
model (including half off the frame), the cached-layer pass depth-tests too, and a viewer-shaped frame
is silent under the validation layer at 4x MSAA. BREAKING for the scene-target API, which shipped
only in 8.15.

Also new since 8.15: DIR.Lib at a5d500b, which fills arbitrary polygons into an `RgbaImage`
anti-aliased (the polygon coverage rasterizer) and carries that rasterizer's tests. The pin moved on
`main` between the two releases without an entry of its own, so this is where it is recorded.

Synced from upstream (SharpAstro/SdlVulkan.Renderer#90). The drawboard consumer is the PDF viewer's
`/3D` annotation, which now draws its model in the page pass like any other page content.

## 8.15

**A depth-tested offscreen scene target, for content whose visibility is geometry rather than draw
order.** Everything this renderer drew was painter's-order 2D — the back-to-front sequence of draws IS
the occlusion — so no pass had a depth attachment. A mesh cannot be drawn that way: its own triangles
occlude each other in an order that depends on the camera, and no CPU-side sort is correct for every
view.

`VulkanContext.SceneTarget` is a sampleable colour+depth target built to `CachedLayer`'s rules — one
target per frame in flight, fixed capacity, colour finalising to `ShaderReadOnlyOptimal` with its own
descriptor set — so the result composites through the existing `DrawTexture`. It is a separate pass
rather than depth on the main one because compatibility is per-attachment and the pre-baked pipelines
are shared: a depth attachment on the swapchain pass would force one onto the cached-layer, damage and
thumbnail passes too. `VkMeshPipeline` draws into it, with its own 96-byte push-constant layout, and
`VkRenderer` gains `EnsureSceneTargets` / `BeginScene` / `DrawMesh` / `EndScene`.

`FillSubpassDependencies` is widened with the depth stages rather than the scene pass carrying its own
list, since dependencies are part of render-pass compatibility and the count has to match everywhere.

Synced from upstream (SharpAstro/SdlVulkan.Renderer#89), where it landed first as generic renderer
capability. The drawboard consumer is the PDF viewer's `/3D` annotation support.

## 8.14

**The stroke pipeline is instanced: 16 bytes a segment, not 144.** A stroked line segment is drawn
as a quad — two triangles, six vertices — and the vertex buffer used to hold all six, each carrying
the segment's two endpoints (`aP0`, `aP1`) plus a per-vertex `(side, end)` selector: 6 floats x 6
vertices = 144 bytes to describe one line. The endpoints were identical across all six.

Now one INSTANCE per segment carries just the two endpoints (`vec2` + `vec2` = 16 bytes), and the
six quad vertices are expanded from `gl_VertexIndex` in `stroke.vert` against a constant corner
table. `DrawPersistentStrokes` / `DrawStrokeSegments` take a SEGMENT count and issue
`vkCmdDraw(6, segmentCount, ...)`; the binding is `VkVertexInputRate.Instance` at a 4-float stride.
The rasterised result is unchanged — the corner table reproduces the old six vertices in the same
winding — so this is a memory/bandwidth change with no visual one.

It is a ~9x cut in stroke vertex data, which on a dense CAD sheet (millions of hatch segments) is
the dominant cost in three places at once: GPU vertex memory, the managed heap that holds the
buffer before upload, and the on-disk geometry cache. One sheet of a 47-page architectural set went
from ~1.2GB of resident stroke vertices to a small fraction of that.

**Vertex-format break for stroke producers.** A consumer feeding `DrawPersistentStrokes` /
`DrawStrokeSegments` must now emit 4 floats per segment (`P0.xy, P1.xy`) rather than 36, and pass a
segment count rather than a vertex count. Nothing else in the draw API changes.

## 8.13

**BEHAVIOUR CHANGE: text sits on the FACE's baseline, not on its own ink.** Following DIR.Lib 8.13,
`DrawText` stops centring the measured bounds of the run it was handed. Centring the ink made the
baseline a function of the text: "a" landed at one height, "b" lower because its ascender inflated the
box, "g" higher because its descender did. One label never looks wrong; a ROW of independently centred
labels cannot agree, which is where it shows (a board's file letters step at b, d and g; a toolbar steps
wherever one caption carries a descender). Every vertically centred run moves slightly, and runs that
used to disagree now line up.

The formula is no longer restated here. It lives in `DIR.Lib.TextBaseline` (`LineHeightFactor`,
`LineHeight`, `WithinLine`), because it had four copies, this renderer among them, one of them inverted.
Face metrics come from `SdfFontAtlas.Rasterizer.GetVerticalMetrics`; a face that declares no hhea falls
back to the run's ink exactly as before.

**Deferred destruction** (`VulkanContext.DeferDestroy` / `VkRenderer.DeferDestroy`,
`PendingDeferredDestroys`). Hand an image view, image, memory, buffer or shared-pool descriptor set to
the context instead of destroying it, and it is destroyed once every frame that could reference it has
retired: the frame being recorded and every frame in flight. Retirement is read off the fence waits the
frame loop already performs, so it costs no drain. `VkTexture.Dispose` goes through it, so disposing a
texture in the frame that drew it is now legal.

The drains this library offered retire PREVIOUS frames and cannot retire the one being recorded, so
destroying a resource mid-frame was correct only if nothing earlier in the same frame had bound it, a
property of call order across hooks a consumer usually does not own. Getting it wrong reaches the GPU as
a dangling view: validation reads it as `vkCmdBindDescriptorSets(): ... VkImageView was destroyed`, the
NVIDIA driver as `nvlddmkm 153`, Windows as a `LiveKernelEvent 141` watchdog with the process gone.
Adoption notes, including the per-frame descriptor-set pattern that goes with it, are in
`docs/deferred-destroy-adoption.md`.

**`TryWaitAllFramesIdle`**, the between-frames drain a consumer needs: bounded, and it reports failure
rather than throwing, so a wedged GPU cannot hang the caller.

**Swapchain teardown flushes the present queue.** `RecreateSwapchain` / `PrepareForSurfaceLoss` /
`RecoverFromGpuError` follow their bounded fence drain with a `vkQueueWaitIdle` before
`CleanupSwapchain` destroys the swapchain and its per-image render-finished semaphores, but only when
the drain SUCCEEDED. The fence drain waits on graphics submits; present is a separate queue operation
gated by no fence, so a fence-only drain left the images and present semaphores still in use by
`vkQueuePresentKHR` when they were destroyed. Validation flagged it on every window resize
(VUID-vkDestroySwapchainKHR-swapchain-01282, VUID-vkDestroySemaphore-semaphore-05149): harmless on
desktop NVIDIA, which serialised, but this is the destroy-while-in-use pattern that surfaces on Adreno
as a rejected `vkQueueSubmit`. Gating on drain success keeps the no-hang property: a wedged GPU still
forces the teardown, exactly as before.

**The damage pass's `loadOp LOAD` is ordered after its own layout transition.** The shared external
dependency admitted `COLOR_ATTACHMENT_WRITE` alone, and a LOAD reads, so synchronization validation
reported a READ_AFTER_WRITE hazard once per swapchain image on every partial frame. The read is
admitted for every pass, not just the LOAD one: dependencies are not among the things render-pass
compatibility exempts, so widening one pass alone made it incompatible with the framebuffers and
pipelines built against the other (VUID 00904 / 02684). Only consumers of `AddFrameDamage` ran it.

**Inspector:** `move` is declared as an MCP tool. The verb has been on the wire since 8.9, added
precisely because press-based verbs cannot drive hover (`click`, `drag` and `press_hold` all arrive
with a button DOWN), but it was never declared, so every MCP-driven session had a hole exactly where
hover behaviour lives. A missing argument now says WHICH argument was missing.

CI runs on current action majors (checkout v7, setup-dotnet v6, upload-artifact v7).

## 8.12

Follows DIR.Lib to 8.12: `Node.Anchored` places one child at its own measured size inside a rect rather
than filling it, so a floating panel over a canvas states WHERE it floats instead of computing pixels;
`IconKind.Pan` and `IconKind.IBeam` join the icon family; and DIR.Lib's icon drawings move to their own
partial file.

Nothing here changes. `Anchored` is arranged by the engine and reaches `PixelWidgetBase`'s painter as
one more node in the pre-order list, and the two marks arrive at `DrawLayoutIcon` as two more kinds.
The inert `DIR.Lib` `PackageVersion` moves with the pin, as ever.

## 8.11

Follows DIR.Lib to 8.11, which adds `IconKind.Search` -- a lens with a handle -- and
`Content.TextInput.LeadingIcon`, a mark drawn inside a field at its leading edge with the text starting
after it.

Nothing here changes for either. The mark reaches `PixelWidgetBase`'s existing `DrawLayoutIcon` as one
more kind, and the field's leading room is stated in `TextInputRenderer` where the measure pass and the
paint both already read their shared inset from. What it buys a consumer is that a search bar stops
being a box with a placeholder in it: the affordance survives the first keystroke, which is when a
reader glancing back at a bar full of results needs to know which box was the query.

The inert `DIR.Lib` `PackageVersion` moves with the pin, as ever -- it decides nothing here, and left
behind it rots in silence.

## 8.10

Follows DIR.Lib to 8.10, where an icon takes its size from the text it sits beside:
`Layout.Builder.Icon(kind, color: c)` with no size puts the mark at `Content.Icon.TextSizeRatio` of
the font size of the run in the same container. Nothing in this repo has to change for it -- the
resolution happens in DIR.Lib's container factories, so `Content.Icon.Size` still arrives at
`PixelWidgetBase`'s painter as one concrete number -- and a consumer's chip stops restating its own
label's font size to size its caret.

The inert `DIR.Lib` `PackageVersion` moves with it. It decides nothing here (the csproj reaches
DIR.Lib through the submodule `ProjectReference`), but left behind it rots silently, which is what
`fix(deps)` had to correct once already after it had drifted to 7.16 against a submodule at 8.3.
## 8.9

Damage-based repaint: a frame can preserve the previous one and paint only the region that changed.
`BeginFrameRenderPass` picks a `loadOp = Load` variant of the swapchain pass — identical in
attachments, samples, subpass refs and dependency pair, so the pre-baked pipelines stay compatible —
and confines the frame to the accumulated damage. Render area and scissor are the region while the
VIEWPORT stays the full surface: an app submits geometry in surface coordinates, so shrinking the
viewport would squash the frame into the region rather than crop it to it. `AddFrameDamage` /
`MarkFullFrameDamage` declare it, and every clip is intersected with it, since DIR.Lib has already
intersected a clip with its parents but knows nothing about damage.

Damage is tracked PER SWAPCHAIN IMAGE, which is the only hard part. With 2-3 images in rotation the
image acquired this frame holds the frame from 2-3 frames ago, so what must be repainted into it is
the union of every frame's damage since THAT image was last painted. Using the current frame's damage
leaves stale pixels that appear only at particular frame counts and only in the images that missed an
update — an intermittent glitch with no visible connection to bookkeeping. `SwapchainDamage` is a
separate type so that algorithm is testable with no device, and nine tests do exercise it.

MSAA takes the clearing path unconditionally: the multisample attachment is transient and cannot be
reloaded from the resolved image, so `CreateLoadRenderPass` returns Null, which is correct rather than
merely safe.

`VulkanContext.CachedLayer` renders expensive, rarely-changing content into a sampleable secondary
target on the live device, so a frame that changed nothing but its chrome blits it instead of
re-shading it. It is a sibling of `ThumbnailCapture`, not of `CreateOffscreen` — the pass is recorded
into the frame's OWN command buffer from `OnPreRenderPass`, so there is no extra submit, no extra
fence and no queue-stalling wait. ONE TARGET PER FRAME IN FLIGHT is correctness, not tuning: the
frame fence retires frame N-2, never N-1, so a single shared target would be rewritten while the
previously submitted frame was still sampling it — the hazard `VkFontAtlas.Grow` guards with a drain,
and the one an Adreno X1-85 answers by failing the next submit.

`SdlVulkanWindow` implements `SharpAstro.AppShell.IActivatableWindow`, so a single-instance hand-off
can bring a window forward with the correct restore behaviour. The three members it needed already
existed; what was missing was the RULE, and two applications wrote it independently and both got it
wrong the same way — restore, then raise. Restoring un-maximises, so opening a second file knocked a
maximised window back to its floating size; raising without restoring leaves a minimised window
off-screen at -21333,-21333 while holding input focus. Restore only when actually minimised.

That adds a dependency on SharpAstro.AppShell, one small managed assembly whose own only dependency
(`Microsoft.Extensions.Logging.Abstractions`) this package already had. It is taken from nuget.org
through upstream's conditional-sibling shape kept verbatim, unlike the DIR.Lib submodule reference:
AppShell is not forked, so the PackageReference the probe falls through to is the real package rather
than a different codebase.

The inspector gains a `move` verb. Both existing pointer verbs press a button, and a press means
something — in a viewer it starts a pan — so hover-driven behaviour was undrivable: highlights,
tooltips, the cursor shape, and any repaint decided by where the pointer is.

`SdlWindowView.OnBeforeFrame` runs once a frame is committed to, before the pass opens, because damage
has to be declared there — by the time `OnRender` runs the pass is already begun. Deliberately
distinct from `CheckNeedsRedraw`, which is a predicate deciding WHETHER to draw; giving that side
effects would mean a declined frame reconfigures the next one.

`TryWaitPriorFramesIdle` is public, so a consumer destroying its own sampled texture can use the
bounded drain instead of an unbounded `vkDeviceWaitIdle`.

`ResizeOffscreen` now drains with `TryDrainDevice` instead of `vkDeviceWaitIdle` — it was the last
unbounded, unguarded device wait in the class, where every sibling is either bounded or
`IsGpuStuck`-guarded and `VkFontAtlas` engineered its per-Flush wait away entirely. On a wedged GPU the
raw call blocks its caller forever, and the offscreen path is reached from export, so an export would
hang without ever saying why. `TryDrainDevice` rather than `TryWaitPriorFramesIdle`, because the latter
excludes the CURRENT frame's fence by design — right for a mid-record atlas grow, wrong here, since
`ResizeOffscreen` runs between frames where that index can still hold the pending submit most likely to
be reading the old target. Same trade the swapchain-recreate and surface-loss paths already take: on
timeout it proceeds, because the target is being destroyed and recreated regardless.

Follows DIR.Lib to 8.9 for `LayoutDamage` and its unconditional layout capture.

CI: every job is now bounded by `timeout-minutes` (GitHub's default is six hours, which is how an
unreachable apt archive parked a job for an afternoon), and the WebKitGTK install goes through a
caching composite action, so the common path reaches no archive at all.

## 8.3

Follows DIR.Lib to 8.3, which is additive. Nothing in this repo's own source changes, but the
package re-exports DIR.Lib, so a consumer gains it by taking this version. TabStripTree.Build
describes a tab strip as one Layout.Node tree, and TabBar paints through it, so the strip exists
once rather than as a pixel copy and a cell copy that can drift. The + stays imperative: it belongs
to a tab BAR rather than a tab strip, and a nav rail has none. TabStripSide { Top, Bottom, Left,
Right } derives orientation from the side rather than taking it alongside, so a nav rail is the same
widget and a vertical strip on the top edge cannot be stated; TabSizing { Content, Uniform } comes
with it, because sizing a vertical tab by content sets its height from the WIDTH of its label. The
new Render overloads take the strip's whole RectF32, which Bottom and Right need to learn where the
far edge is. TabItem<T> hands a press back as TabClick<T> -- the value the tab selects -- instead of
an index the host maps through a switch nothing checks, and carries Icon, IsEnabled and Tooltip.
CompositeWidget<TSurface> is the base for a widget painting OTHER widgets into one surface: a
child's regions live on the child, so a host asking only the composite misses every control the
children registered -- the pixels stay right and the controls stop answering. It declares its
children once, in paint order, and every aggregate query derives from that list. Also IconKind.Plus
/ Minus, a stepper's pair sharing one bar thickness and centre line.

## 8.1

Follows DIR.Lib to 8.1, which is additive. Nothing in this repo's own source changes, but the
package re-exports DIR.Lib, so a consumer gains it by taking this version. PixelWidgetBase.Pointer
tells a widget where the pointer is; Layout.Node.BgHover(colour) paints a second fill while it is
inside a node's rect, and RenderDropdownMenu highlights the row under it (that one previously
tracked the keyboard alone, so a dropdown stayed dead under the mouse). The fill resolves against
the rect the engine arranged, so what lights up and what the pointer is over cannot drift apart --
which is what a consumer computing the rect a second time could never guarantee. Inert unless a host
sets Pointer, and a host that does must repaint on motion.

## 8.0

Follows DIR.Lib to 8.0, which is BREAKING (see its MIGRATION.md). Nothing in this repo's own source
changes, and nothing here uses the type -- but the package re-exports DIR.Lib to its consumers, so a
consumer that draws a tab strip has to port. TabBar becomes TabBar<TSurface> :
PixelWidgetBase<TSurface>: it takes its Renderer at construction and reads the window's font,
fallback chain and DPI from the shared WindowUiSettings, so TabBar.Scale and the font/fallback
constructor arguments are gone and Render drops its renderer parameter. The bar now registers each
tab, each close button and the + as it paints them, so a press resolves against the strip that is on
screen -- and, through 7.25's frame stamp, against no strip at all on a frame the host did not draw
one. Additive in the same release: ClickableRegionTracker.Regions /
PixelWidgetBase.RegisteredRegions (read back your own regions without the per-call copy) and
PixelWidgetBase.DrewThisFrame, for the input a host resolves by geometry rather than by region and
which therefore cannot decline a stale frame by itself.

## 7.33

Follows DIR.Lib to 7.24: TabBar.Font / .Pad / .Border become public, joining .Height, for a host
that has to draw a tab somewhere the bar does not. A LATER BUILD of the same 7.33 also moved the
submodule to DIR.Lib 7.25 (frame-scoped regions + wrapping result lists) without bumping
Major.Minor, so two 7.33.<run> builds carry different DIR.Lib content. Bump the version with the
pin, not only when this repo's own source changes: the pin IS what this package ships.

## 7.32

Follows DIR.Lib to 7.23: which field in the window has the keyboard, and where its caret was drawn,
move onto the shared WindowUiSettings. Held per widget, a host had to know WHICH widget painted the
focused field in order to ask the right one -- a question with no stable answer, since the field
holding the keyboard moves between them.

## 7.31

Follows DIR.Lib to 7.22, and surfaces the input-method events SDL was already delivering.
SdlWindowView.OnTextEditing carries the in-progress composition (its text, its caret and its
selection length); this backend had a TextInput case and no TextEditing case at all, so the preedit
was read off the wire and dropped. With a CJK input method every keystroke before the commit arrives
on that event and nowhere else, which is why an app handling only TextInput can accept Latin and
nothing else and shows nothing on screen while the user types. An empty text is the normal
end-of-composition signal and is passed through rather than skipped, since the app has to be told
the preedit is gone. SdlVulkanWindow.SetTextInputArea wraps SDL_SetTextInputArea. SDL does not track
the app's caret, so this is the only way the platform can learn where text is being typed; without
it an input method has nothing to anchor to and puts its candidate window over the text.
DebugInspector's layout dump now names a text field: what it holds, whether it has the keyboard, and
its placeholder -- the last so an EMPTY field is still identifiable rather than an anonymous rect.
"Which box is focused" is the question every text-input bug starts from. DIR.Lib 7.22 makes
TextInputRenderer.Render binary-breaking (it returns the caret rect and takes a fallback resolver),
so this is a required rebuild rather than bookkeeping.

## 7.30

Follows DIR.Lib to 7.21: Layout.Builder.TextInput(state, fontSize) declares an editable field, and
the painter registers its TextInputHit + I-beam, so click-to-focus, blur-on-outside and Tab order
follow from a registration a consumer cannot forget to make. Adds TextInputFocus and
TextInputInteraction. Additive -- no API this backend implements changed.

## 7.29

Follows DIR.Lib to 7.20, where clips nest: a push inside a push draws in the intersection and a pop
restores the enclosing clip. The base owns the stack now, so VkRenderer implements
ApplyClip/ClearClip -- one absolute, already-intersected region, which is what vkCmdSetScissor takes
anyway -- instead of overriding PushClip/PopClip. BeginFrame and BeginOffscreenFrame drop the stack:
a scissor lives on the command buffer, so a fresh one has already discarded the region, and a widget
that threw between its push and its pop must not leave every later frame clipped to a rect nobody
can name.

## 7.28

Follows DIR.Lib to 7.19: Renderer.DrawTriangles, a triangle list with a scanline default written in
terms of FillRectangle, so every backend has one. VkRenderer overrides it, so a caller holding this
as a Renderer<TSurface> keeps the FlatPipeline: one draw call for the whole list, against a
row-at-a-time fill that here costs a quad and a push-constant update per scanline. That was the last
primitive the viewer's shared chrome had to reach past the abstraction for.

## 7.27

Follows DIR.Lib to 7.18: RgbaImageRenderer honours PushClip/PopClip, and PixelWidgetBase gains
PushClip(x, y, w, h) / PopClip so a widget can state a clip in the same x/y/w/h terms as everything
else it draws. No renderer change -- VkRenderer already overrode the pair onto the Vulkan scissor --
but it is what lets a widget stop calling SetScissor by name, which is the last renderer method the
shared chrome could not express through the base class.

## 7.26

Four rounds, three of which shipped under 7.25 without saying so; this entry covers them. The
inspector synthesizes double and triple clicks (a `clicks` count on click / clickLabel, emitted as
the full run 1..N, the way SDL delivers one). CursorKind.ToSystemCursor maps DIR.Lib's cursor
vocabulary to SDL's, beside the existing scancode and keymod mappings — so a widget states a cursor
on the region it drew and the host does not keep its own table. The inspector's `scroll` now takes
modifiers too, like click and drag: a wheel tick usually means something else with one held (Ctrl
zooms, Shift scrolls sideways), and an app reading that off the global keyboard state cannot be
driven there by any synthesized input. And DIR.Lib to 7.24: cursor as a property of a clickable
region, TextInputColors as a per-call parameter, caret icons, a width sample for a readout that must
not jitter, and padding stated per axis. All additive.

## 7.25

Additive, two things. SdlVulkanWindow.SetIcon(RgbaImage) sets the window's icon: title bar, taskbar
or dock button, alt-tab entry (synced from upstream SdlVulkan.Renderer 7.12). Not a Windows
convenience, since a Win32 icon resource in the exe covers Windows and nothing else: X11 and Wayland
read the icon off the window. SDL copies the pixels, so the caller's array is free on return. And
DIR.Lib 7.17, whose TabBar takes a Pointer position and hovers itself from it: the tab under the
pointer lifts, and its close mark plates. Both additive; a consumer that calls neither is unchanged.
The viewer consumes both.

## 7.24

Rebuild on DIR.Lib 7.16, whose TabBar can draw a "+" after the last tab and report its click
(ShowNewTabButton / NewTabActive / NewTabHovered / HitNewTabButton). Additive there and here:
nothing in this repo consumes it, and a consumer that sets nothing is unchanged. Bumped so the
viewer can pin a renderer whose DIR.Lib carries the button, rather than reaching around the chain
for it.

## 7.23

The fallout of one device-loss investigation, plus a rebuild against DIR.Lib 7.15. Five renderer
changes had landed on main since 7.22 WITHOUT a version, so they were publishing as 7.22
build-counter republishes; this bump is what gives them one. Four of the five are things the
validation layer had been unable to tell us, because on a host with no Khronos layer installed it
was never actually running (see below). VK_ERROR_DEVICE_LOST is now TERMINAL rather than entering
mid-frame recovery. Recovery rebuilds sync and the swapchain and continues, which cannot work once
the device and every object it owns are gone: each later call returns DEVICE_LOST again, so the
rebuild re-failed on the next submit. Three attempts burned inside 34ms, and the right outcome (hand
the session to a successor) was reached only because the recover-streak detector happened to trip.
That detector logs a "recovery storm" and asks the app to shed load, which reads as a workload
problem and points diagnosis away from a dead device. Event 110 "Recovering swapchain" is now logged
only for errors that path can actually recover; new event 115 names device loss for what it is. Each
swapchain image gets its OWN present-wait semaphore. render-finished was allocated per frame in
flight and indexed by frame slot, but vkQueuePresentKHR's wait completes only when the presentation
engine is done with the IMAGE, and image count is not bounded by MaxFramesInFlight, so with more
images than frames a new submit could re-signal a semaphore an earlier present was still waiting on
(VUID-vkQueueSubmit-pSignalSemaphores-00067). Its lifetime moves onto the swapchain so a resize that
changes the image count rebuilds it. Latent while presentation is regular, which is why it surfaced
over Remote Desktop. ONE shared subpass-dependency pair, in VulkanDevice.FillSubpassDependencies,
used by all six creation sites. Every pass had written its own: render-pass compatibility covers
dependencies, so pre-baked pipelines drawing in a pass with a different dependency count were
rejected (VUID-vkCmdDraw-renderPass-02684, "2 != 1"). And every external dependency used
srcAccessMask = 0, which orders execution but creates no memory dependency against the previous
frame's storeOp write, so the layout transition raced it, a WRITE_AFTER_WRITE hazard on every
alternating pair of frames. srcAccessMask is now ColorAttachmentWrite. Diagnostics that were lying:
validationReport now reports layerAvailable and active, not just the DEBUG + SDLVK_VALIDATION gate.
On a host with no Khronos layer installed it read enabled:true with zero messages and zero hazards,
indistinguishable from a clean run, and was read as one during the very investigation above. A zero
message count is evidence only when active is true. The sync-hazard counter matched only the retired
"SYNC-HAZARD" token and so reported zero while the ring buffer plainly held WRITE_AFTER_WRITE
messages. And a DiscreteGpu PREFERENCE (never a requirement, so integrated-only hosts are
unaffected): both pickers took the first device meeting their requirements, so a machine with both
cards ran on whatever the loader enumerated first, possibly integrated graphics on shared memory.
New event 501 records device name, type, driver version, API version, queue family and how many
devices were enumerated. Nothing had logged the selection, so no GPU report could be attributed to
hardware from our own logs. Then the rebuild: DIR.Lib 7.15 makes TextFit.ShrinkToWidth return a size
it actually measured, so a run fitted with TextTrim.Shrink stops drawing a fraction of a pixel past
its rect. Shrink is opt-in and the default is End, so a consumer that never asks for it renders
byte-identically. That release also records, late, a behaviour change that shipped unannounced in
DIR.Lib 7.12 (this repo's 7.20): a whitespace advance comes from the font instead of being borrowed
from the 'n' glyph, and in DejaVu every measured space had been 1.99x too wide. Text laid out with
space padding is therefore narrower since 7.20; U+2007 FIGURE SPACE is the pad that holds a column,
being digit-width by definition.

## 7.22

Rebuild against DIR.Lib 7.14: a glyph the SDF atlas can never rasterize is given up on after three
attempts and recorded blank, instead of being retried forever. No renderer code change. What changes
for a consumer is the failure MODE of a broken font: previously the atlas re-claimed such a glyph
every frame and IsDirty never cleared, so VkRenderer.FontAtlasDirty stayed true for the session — an
event loop redrew forever and an offscreen capture waited out its whole frame budget, reporting a
pixel difference with nothing about fonts anywhere in it. Now the glyph draws as nothing, the atlas
reports clean, and one line per font names the glyph, the attempts, and whether the font was
registered when we gave up. Also brings ManagedFontRasterizer.IsFontRegistered.

## 7.21

Rebuild against DIR.Lib 7.13, which follows SharpAstro.Fonts 1.11. No renderer code change, no API
change — but GLYPH SELECTION changes, so text can draw differently. An embedded PDF subset whose
only cmap subtable is Mac Roman (1,0) now selects through it rather than falling back to treating
the char code as a glyph index. macOS Quartz writes exactly that shape, and the guess failed two
ways at once: inside a large subset it picked an unrelated glyph (Korean body text drew as
correctly-shaped nonsense in codepoint-sorted order), and in a 2-20 glyph Latin subset it indexed
off the end and drew nothing (commas, list markers and page numbers vanished). Also carried in from
the skipped 1.10 pin: three compounding TrueType hint-interpreter fixes and RTL mark attachment.
Consumers rasterizing text through an unhinted path (e.g. MTSDF atlases) see no baseline movement
from the hinting half.

## 7.20

Rebuild against DIR.Lib 7.12: TextInputRenderer takes a palette, the same shape TabBar got in 7.10 —
a TextInputColors record whose defaults are what it has always drawn, a FromPalette factory, and a
settable TextInputRenderer.Colors. Additive: a consumer that sets nothing is unchanged. No renderer
code change; the pin moves so consumers building through this submodule see the new API.

## 7.19

The Inspector follows SharpAstro.Png 3.4 -> 3.8, and the hashed shader sources are pinned `-text` in
a new .gitattributes. The bake check compares source hashes against Shaders/spirv/sources.sha256,
which makes those files' exact bytes part of the build contract — with no .gitattributes,
core.autocrlf could rewrite them on checkout and SVR0001 would fire on a tree nobody had edited.
Re-baking is the WRONG response to that: the recorded hashes are right and the SPIR-V is
byte-identical, so committing hashes taken from CRLF bytes only moves the warning to Linux.
Submodule bump for DIR.Lib's matching refresh.

## 7.18

Dependency refresh, no renderer code change. Vortice.Vulkan 3.2.1 -> 3.2.3 is the only one a
consumer sees, and it moves in TWO places: the CPM file here and an inline pin in
SdlVulkan.Renderer.Tests, which sits outside src/SdlVulkan.Renderer/ and so is out of that
Directory.Packages.props' scope. Bumping one alone fails restore on NU1605. Also
Microsoft.Extensions.Logging.Abstractions 10.0.0 -> 10.0.10, SourceLink 10.0.300 -> 10.0.301, and a
DIR.Lib submodule bump carrying the same kind of refresh.

## 7.17

A space moves the pen. An ink-free glyph keeps its own hmtx advance now (DIR.Lib 7.11 submodule
bump), and VkFontAtlas caches that blank entry rather than discarding it, so a glyph with no pixels
stops re-entering rasterization on every draw. Text laid out through the bitmap atlas gets the
font's real space width where it used to get the 'n' glyph's — visibly narrower, and correct. Text
laid out by glyph id (any shaped run) gets a space at all, where it previously ran every word
together.

## 7.16

Rebuild against DIR.Lib 7.11: BREAKING for anyone constructing a UiPalette. It gains eight roles and
becomes a sealed record with required members, so default(UiPalette) — every role transparent black,
painted silently — is now a compile error instead. Five of the new roles derive from the role they
extend. Note HeaderText moved from required to derived-from-Accent: a palette that omits it gets the
accent, so a near-white header colour has to stay stated rather than falling out of the port. No
renderer code change; the pin moves so consumers building through this submodule see the new API.
See DIR.Lib's MIGRATION.md.

## 7.15

Rebuild against DIR.Lib 7.10: TabBar's colours are a palette rather than private static fields, so a
host can theme the tab strip, and TabBarColors.FromPalette derives that palette from the UiPalette
chrome roles a host may already hold. No renderer code change; the pin moves so consumers building
through this submodule see the new API.

## 7.14

BeginThumbnailCapture takes the clear colour instead of assuming white. The capture target was
cleared to a hard-coded (1,1,1,1) "white page background", which is fine while every page is white
and wrong the moment a consumer renders a dark one: the ink inverts, the sheet does not, so the
thumbnail comes back as light text on white paper and reads as a bug in the ink. Now explicit,
matching BeginOffscreenFrame, which has always taken its clear colour. Breaking for direct callers
of BeginThumbnailCapture / BeginThumbnailCapturePass -- pass white to keep the old behaviour.

## 7.13

The inspector says what a refused request was missing, and a batch step and a direct call accept the
same parameters. Brings the inspector request parsing in line with upstream, which had moved on:
readers now NAME the parameter they wanted instead of surfacing GetProperty's "The given key was not
present in the dictionary", which reached the caller as the entire explanation of a refused step and
said nothing about which step, which parameter, or what would have worked. `text` accepts either the
batch contract's spelling or the `s` the direct verb has always sent, and postSignal reads args as
an object OR argsJson as a string -- a batch step passing argsJson previously reported success and
then did nothing, because every field fell back to its default, and for a set-view signal whose
fields all mean "leave unchanged" that is indistinguishable from working. DEBUG-only surface; 12
tests come with it.

## 7.12

Offscreen rendering survives a rejected queue submit instead of hanging on it. The dropped frame
handling added in 7.9 covered the swapchain path only, so on hardware that returns
VK_ERROR_INITIALIZATION_FAILED from vkQueueSubmit an offscreen frame threw, and threw before
advancing the frame index — leaving that fence reset with nothing behind it to signal it, so the
next offscreen frame waited on it forever with no timeout. A TIFF export or thumbnail capture of a
heavy page could therefore hang outright. Offscreen submits now retry a rejection (the frame IS the
output, so it is retried rather than dropped) and a submit that never took is recorded as such, so
no wait can park on an unsignalable fence. Readback does the same and fails loudly rather than
returning an unwritten buffer as pixels. Also fixes the swapchain path leaving a stale pending mark
when a rejection followed an earlier successful submit on the same frame index. No API change.

## 7.11

Rebuild against DIR.Lib 7.9: a PDF font's own /Encoding now decides which glyph a char code selects,
so embedded name-keyed CFF subsets stop drawing unrelated glyphs. Carries SharpAstro.Fonts 1.8,
which loads PDF subset fonts whose cmap a subsetter malformed (previously the whole font was
rejected and every glyph fell back to a system face). No renderer API change.

## 7.10

Lockstep rebuild against DIR.Lib 7.8 (submodule 7.7 -> 7.8). No renderer code change; the CPM pin
already tracked 7.8.*, so CI was restoring 7.8 while a local build used the 7.7 submodule — this
closes that split. BEHAVIOUR CHANGE flowing through from DIR.Lib, not additive: the PIXEL painter
now fits every text run to the rect the layout engine arranged for it, so a run left on the default
TextTrim.End ellipsizes where it used to start at the rect edge and overhang its neighbour.
TextTrim.Shrink (scale down, keep every character) and TextTrim.None (the previous overhang) are
available for callers that want the old shape. DIR.Lib 7.8 also derives AssemblyVersion from its
version property, fixing the same ships-the-wrong-identity bug this repo had: DIR.Lib and
DIR.Lib.Shaping had published 6.4.0.0 since 6.5.

## 7.9

GPU-WEDGE ROOT CAUSE, plus the forensics that found it. Four parts, one release. (1) wedge
forensics: the breadcrumb logged when a fence sticks now carries device-object churn
(buffer/image/memory create+free since the frame that hung, counted on VulkanDevice and noted by
VkTexture) and the idle gap since the last clean frame — a field wedge arrived with the atlas half
of the breadcrumb reading all zeros and the actual churn had to be dug out of host logs. The "fence
late" line carries the gap too, so recovered episodes are data points as well. NEW:
VulkanDevice.ChurnCounters/DeviceChurn, VkRenderer.DeviceChurnBreadcrumb. ADDITIVE. (2) a frame's
fence is now reset immediately before the submit that signals it, instead of in BeginFrame.
Everything in between — atlas flush/grow, texture uploads, the consumer's whole render callback —
used to run with a fence only EndFrame could signal, so any exit that skipped EndFrame orphaned it
permanently and the next BeginFrame waited on a fence nothing would ever signal: indistinguishable
from a hung GPU, but with the GPU idle. Same fix on the offscreen path, where the wait is unbounded
and the hang therefore permanent. Added VulkanContext.AbortFrame (resolve a frame abandoned mid-way,
so its acquire semaphore and image do not leak into the next), VK_ERROR_DEVICE_LOST now reported
distinctly instead of as a generic VkException, and a submission ledger on the wedge breadcrumb that
states whether the fence being waited on ever had work submitted under it. Queue/command-pool
external synchronization is asserted (single-owner submission) rather than locked. NEW:
VulkanContext.AbortFrame/SubmissionLedger/DeviceLost, VkRenderer.AbortFrame/SubmissionLedger.
ADDITIVE. (3) the actual root cause of the field wedges, caught live by the ledger above: Adreno's
spec-illegal VK_ERROR_INITIALIZATION_FAILED from vkQueueSubmit is a REAL rejection (the work never
executes; the old tolerance believed it did), so a rejected submit is now a dropped frame: fence
left unmarked and never waited on (a fence with no submission behind it cannot signal — waiting on
it WAS the wedge), present skipped, acquire semaphore replaced, pending thumbnail capture cancelled,
frame index advanced. The stuck-fence recovery drain now runs even in stuck mode (it is on the
sacrificial task, and destroying sync objects a slow frame still references is what poisoned the
driver into rejecting), and all drains skip fences with nothing pending. (4) the renderer's
unconditional diagnostics (wedge forensics, recovery decisions, driver anomalies) now log through an
injectable ILogger: SdlVulkanLog.Logger (defaults to a stderr sink so unwired hosts keep today's
output — the breadcrumbs are the black box and must not be droppable by omission), with every
message a [LoggerMessage] source-generated event (compile-time templates, IsEnabled-gated,
allocation-free; ids 1xx event loop, 2xx context, 3xx readback, 4xx validation). Templates reproduce
the exact former stderr text, so log-grepping tooling is unaffected. RenderDiag stays
[Conditional("DEBUG")] raw stderr. NEW dependency: Microsoft.Extensions.Logging.Abstractions
(interface-only). NEW: SdlVulkanLog. ADDITIVE. Later in 7.9, no X.Y bump: AssemblyVersion is now
DERIVED from VersionMajorMinor for every project instead of being restated as a literal per csproj,
and the DIR.Lib pin moves 7.5.* -> 7.8.* to match upstream. Both come down from upstream, which had
already corrected them. The AssemblyVersion half matters most: CI stamps -p:Version and
-p:FileVersion but NOT -p:AssemblyVersion, so where a stale VersionPrefix only spoiled a local pack,
a stale AssemblyVersion SHIPPED — SdlVulkan.Renderer published 6.11.0.0 and both WebView packages
6.0.0.0 right through 7.9, each against an informational version a major or more ahead. All three
are now 7.9.0.0. Deliberately not a minor bump: the value only moves UP, and the runtime rejects a
loaded assembly LOWER than the compiled reference, never higher, so anything already built against
6.11.0.0 or 6.0.0.0 keeps loading.

## 7.7

Lockstep rebuild against DIR.Lib 7.7. No renderer code change. A layout tree can now state a
hyperlink, and a text run which end it trims (new DIR.Lib TextTrim); ten dangling <see cref> targets
in DIR.Lib's own docs now resolve. DIR.Lib's SharpAstro.LALR.CC pin also moves 3.1.* -> 4.7.*, which
only ever bound CI — a local build swaps it for the sibling ProjectReference, which is how it sat a
major behind unnoticed. ADDITIVE.

## 7.6

Descriptor sets and samplers stop being a fixed budget. The descriptor pool was created once with
maxSets 512 and treated as a hard ceiling, so a page carrying a few thousand small images ran the
device out — and since the glyph atlas draws from the same pool, the allocation refused could be
TEXT as easily as an image. Pools cannot be resized, so growth is by chaining: VulkanDevice adds a
pool when the current one is spent. Freed sets are recycled rather than returned to the driver
(every set shares one combined-image-sampler layout, so a returned set is re-pointed at another
image), which also keeps handles valid instead of invalidating one an in-flight command buffer may
still name, and keeps the pool count tracking PEAK live sets rather than growing with churn.
VkTexture no longer creates a sampler each — identical settings every time, no per-image state, and
thousands of them walked into maxSamplerAllocationCount as a second ceiling behind the first; one
shared VulkanDevice.LinearClampSampler replaces them. NEW: DrawTexturedQuadRegion draws an arbitrary
quad from a UV sub-rect, so many small images can share one atlas texture. FIX: a failed page
allocation in the SDF backend left its image and memory behind. Lockstep with DIR.Lib 7.6. ADDITIVE.

## 7.5

Lockstep rebuild against DIR.Lib 7.5. No renderer code change. DIR.Lib now resolves installed fonts
by the family each face DECLARES rather than by a guessed file name, so a face whose file isn't
named after it resolves (Segoe UI Symbol lives in seguisym.ttf) and so does every face of a .ttc
past the first — both previously unreachable. Those are named by FontFaceId (path, or path#index for
a collection), which ManagedFontRasterizer honours; since the id is already every glyph/atlas/shaper
cache key, faces separate without further plumbing. FontFallbackResolver gains
TryResolveFont/CanRender and role-based construction, and PixelWidgetBase.FontFallback carries
per-run fallback into the declarative painter. Additive.

## 7.4

Lockstep rebuild against DIR.Lib 7.4. No renderer code change. DIR.Lib gains per-axis
PixelMeasureContext scales plus a CellAuthored factory, so a cell-authored tree arranges on a pixel
surface, and PixelWidgetBase Arrange/Paint/RenderLayout gain overloads taking the measure context
itself — the painter reads FontPath/FontScale/radius from the same object the measure pass used,
rather than a dpiScale threaded into both by hand. Additive: the scalar overloads delegate with an
isotropic context, so this renderer paints byte-identically.

## 7.3

DebugInspector folds onto DIR.Lib's DebugInspectorCore (needs DIR.Lib 7.3): 940 -> ~600 lines. Gone
are the private TCP accept loop, the newline framing, the discovery responder and descriptor, the
command queue, the whole InspectorCommand record hierarchy with its BuildCommand parser, and the
batch/wait state machine -- all of it duplicated what the core does. What stays is what is actually
SDL: the verbs, ResolveInputKey/ResolveModifier, and pressHold, now expressed as a background
IDebugInspectorOperation (pressed in Begin, released in Advance, deliberately NOT exclusive so a
screenshot can be taken mid-hold). The prior split had been measured -- only ~48 lines touched SDL --
but that measured SDL-COUPLING, not shareability: a frame-stepped batch calls no SDL function yet
presumes a loop with frames, which the core could not express until now.
ONE discovery protocol: `dir-inspect` on 239.255.77.91:47892, was `sdlvk-inspect` on
239.255.77.90:47891. A sidecar now tells surfaces apart by the `kind` field ("sdl") rather than by
which port answered, and drops replies it cannot drive. The sidecar moves in lockstep.
SECURITY: DebugInspectorOptions.BindAddress defaulted to IPAddress.Any, so this command server --
which injects input, captures the framebuffer and reads app state -- accepted connections from the
whole LAN. The core binds LOOPBACK with no opt-out.
BREAKING, but only in a DEBUG build: DebugInspectorOptions loses BindAddress, Port, DiscoveryGroup
and DiscoveryPort. The core owns addressing, so they could only be accepted-and-ignored, and a
`Port = 5000` that silently does nothing is worse than one that fails to compile. The whole type is
#if DEBUG, so it is ABSENT from this published Release package and no package consumer can hit
this; only a local Debug build against the sibling can, which is exactly who needs telling.
EnableDiscovery survives -- not announcing yourself is still a real choice.
ping now answers with the core's {"ok":true,"protocol":N,"app":"..."} rather than the bare string
"pong". The sidecar accepts BOTH, because it ships separately from the app it drives: its old
`GetString() ?? "pong"` would have THROWN on an object, and its liveness probe would have reported a
healthy app as dead. It also now connects to 127.0.0.1 instead of the discovery reply's source
address, which a Hyper-V or WSL bridge makes the one address guaranteed to refuse a loopback-bound
server. Corrected a sidecar comment claiming the pump drains from OnPostFrame: it is
OnLoopIteration, which is why a minimized window still answers and is correctly reported alive.
4 host-contract tests (suite 43 passed / 1 skipped).

## 7.2

The inspector REFUSES an unrecognised `mods` string instead of resolving it to None. Behaviour
change, deliberate: resolving the unknown to None delivered a BARE key or click, and a bare key is
frequently a different valid binding rather than a no-op -- so a typo ("ctlr") or an unsupported
modifier ("Cmd") surfaced as the app IGNORING a correct chord rather than as a bad request. The
worked example is chess, which flips its board on Ctrl+F while bare `f` selects file f. This also
made ResolveModifier the one resolver in DebugInspector that did not reject what it could not
understand -- ResolveInputKey has always thrown, listing the valid names -- so this is a
consistency fix as much as a safety one. A partial match still resolves ("ctrl+cmd" is Ctrl), so a
chord that CAN be delivered is never blocked; only text with nothing recognisable is refused. The
four sidecar tools carrying `mods` (click, key, drag, pressHold) all default to "None" and say so,
so no existing driver changes. Console.Lib 4.7 made the same call for the terminal inspector's
`key` verb; the two now agree. ResolveModifier/ResolveInputKey are internal (not private) with
InternalsVisibleTo the test project, since what an injected key MEANS is otherwise only observable
against a live SDL window -- 20 tests.

## 6.33

VkRenderer.FillRoundedRectangle: a real GPU override of DIR.Lib 6.20's scanline
fallback. One rounded-box SDF quad per rect instead of one FillRectangle per row, with
antialiased corners, and single-coverage so a translucent fill blends exactly once.
New roundrect.vert/.frag + RoundRectPipeline. The box parameters (half extents, radius)
ride on VERTEX ATTRIBUTES, not push constants, so the shared 84-byte push block stays
byte-identical across every pipeline -- growing it for one pipeline is the per-stage
mismatch that ellipse.vert documents as an llvmpipe shader-compiler SEGV. A zero radius
delegates to FillRectangle, so the square path is untouched.
Re-pins DIR.Lib 6.19.* -> 6.21.* (FillRoundedRectangle lands in 6.20, Layout.Node.Radius
in 6.21; pinning straight to 6.21 keeps this a single re-pin).

## 6.30

DeviceTransform GPU compose (needs DIR.Lib 6.17). VkRenderer.DeviceTransform folds the
content->device affine into the projection in UpdateProjection — the compose stays a
Matrix3x2 (2D affine, no wasted lanes) and only widens to the mat4 push-constant at upload,
so the whole frame (text included) rotates/scales as one. Identity transform is byte-
identical to the previous screen-space projection. Verified via offscreen render + readback
(180° flip moves a top-left fill to the bottom-right).

## 6.19

Opt-in Vulkan validation diagnostics (VulkanValidation). The Khronos validation layer's
output was previously enabled in DEBUG but dropped to the loader's default sink; now a
debug-utils messenger routes it to a prefixed stderr line + a bounded ring buffer. Adds an
opt-in SYNCHRONIZATION validation switch (the GPU memory-hazard checker behind the wedge
class) and a validation_report inspector/MCP tool. Gated: DEBUG or SDLVK_VALIDATION=1
(+ SDLVK_SYNC_VALIDATION=1 for sync); zero cost + no layer in a normal Release build.

## 6.18

Idle the render loop while a window is minimized. A minimized window reports a non-zero
pixel size on Windows, so the old size guard never caught it and the loop busy-spun through
swapchain recreation (~270ms/frame) for invisible frames. Gate redraw on the SDL minimized
flag (SdlVulkanWindow.IsMinimized): ~0% CPU while minimized, instant repaint on restore.
DEBUG-only: inspector minimize/maximize/restore commands + a per-iteration command pump
(SdlEventLoop.OnLoopIteration) so commands drain on a minimized window.

## 6.17

GPU-wedge resilience. Stuck-fence recovery now runs on a sacrificial background task the
render thread only polls (on a truly hung GPU the driver can block INSIDE vkFreeMemory /
teardown — observed on Adreno: the old synchronous recovery froze the render thread
permanently); deadline blown or repeated stuck escalations → OnGpuWedged (new host
callback) + clean loop stop. SDF atlas: per-frame upload BYTE budget alongside the glyph
count cap (MTSDF quadrupled bytes/glyph vs R8), one-frame quarantine for glyphs on a
just-appended page (first transition and first sample no longer share a submission), and
a FrameStats wedge breadcrumb logged at fence-stuck escalation.

## 6.16

Re-pin DIR.Lib 6.6 -> 6.8. DIR.Lib 6.8's DIR.Lib.Shaping satellite is rebuilt against
SharpAstro.Fonts.Shaping 1.5.551 (Fonts.Lib F6 zero-alloc bidi + F7 HarfBuzz-style
coverage-digest lookup skipping, ~3-4x faster shaping). Renderer core is unchanged; apps
that plug DIR.Lib.Shaping's ShapingTextShaper into renderer.TextShaper get the speedup.

## 6.15

Shaped-text GID-direct atlas fetch. DrawText/MeasureText now honor ShapedGlyph.Glyph (the
substituted glyph id from an ITextShaper -- GSUB ligatures, Arabic joined forms, ...),
fetching the SDF/bitmap atlas by glyph id instead of the source codepoint. Adds
VkFontAtlas/VkSdfFontAtlas.GetGlyphByGid + VkRenderer.PreWarmSdfGlyphByGid. Opt-in via
renderer.TextShaper (e.g. DIR.Lib.Shaping's ShapingTextShaper); the default AdvanceShaper
per-rune path is byte-identical to before. Bumps DIR.Lib pin 6.5 -> 6.6.

## 6.9

Inspector describe_layout MCP tool -- serializes the FULL arranged DIR.Lib.Layout tree (depth +
kind + rect + content/bg/hit chrome), not just the clickable subset describe_ui shows. Needs
DIR.Lib's ArrangedNode.Depth + PixelWidgetBase.GetCapturedLayout + LayoutInspection (DIR.Lib 6.0.x).

## 6.8

Inspector render-thread watchdog -- render_liveness MCP tool + ProbeRenderAsync (ALIVE/BLOCKED/DEAD
via a short-budget ping that round-trips ON the render thread; detects a wedged render loop).

## 6.7

Lockstep rebuild against DIR.Lib 6.0 (layout namespace + Layout.Builder DSL).

## 6.5

Live-device thumbnail capture (VulkanContext.ThumbnailCapture + VkRenderer
BeginThumbnailCapture/EndThumbnailCapture/TryGetThumbnailCapture) — re-issues already-
tessellated geometry into an offscreen target at thumbnail scale, non-blocking readback.
Plus SDF atlas per-page LRU eviction (replaces EvictAll thrash) + bounded disk-load drain.

## 6.4

Rebuilt against DIR.Lib 5.0 (layout engine + PixelMenuWidget); removes VkMenuWidget
(superseded by DIR.Lib's surface-agnostic PixelMenuWidget).

## 6.0

Multi-window — one VulkanDevice shared across windows (SdlVulkanApp); VulkanContext split into
device-level (VulkanDevice) + per-window state; multi-window SdlEventLoop. Breaking: standalone
consumers move to SdlVulkanApp. Adds opt-in SDF glyph disk cache + window placement/morph API.

## 5.1

VkRenderer overrides DIR.Lib's PushClip/PopClip → Vulkan scissor (needs DIR.Lib >= 4.4).

## 5.0 (breaking)

Multi-page SDF glyph atlas. The atlas is now a list of fixed-size
page textures (default 2048²); a full page appends a new page instead of reallocating, so
glyph-atlas growth no longer does a vkDeviceWaitIdle + image realloc + re-upload (the visible
frame stall). Internal change to VkSdfFontAtlas + the SDF draw path; the public VkRenderer API
is source-compatible (the optional sdfInitialAtlasDim param now sizes a page).
