# Local Photo Demo

[10 Timeline Exploration](10-Timeline-Exploration) · [Home](Home) · [12 Design System](12-Design-System)



> Source: official site design white paper v0.3 · Chapter 9 of the original white paper. The original's confirmed, candidate and to be verified statuses are retained.

<a id="s-9"></a>

The pre-release homepage provides photo demo capabilities built on the principle of browser-local processing. By selecting files or dragging them in, users temporarily use their own photos to experience Pebril's photo river, gathering and ordering, and timeline; the "upload" here is a selection action in the interface and does not mean that photos are sent to a server.

<a id="s-9-1"></a>

## 9.1 Photo Source Independence — image source decoupled from display and motion

By default it displays the 1920 × 1080 (16:9) website sample material preselected by the project side; after the user selects local photos, the current display data source is switched to the user's photos, and the default material can be restored at any time.

Owner update (2026-10-25), superseding the whole-source replacement described above: each valid local photo replaces one remaining sample photograph, prioritizing occupied river slots. Untouched samples and previously selected local photos remain available. Additional batches accumulate; after all 25 samples are replaced, further valid photos are appended without a 25-photo limit. All scenes still share one photo source and motion system.

What is replaced is the photo data, not the motion system: the default sample images and local images share the elastic cards, spatial constraints and the same six-stage Memory in Motion narrative of [Section 6.3](06-First-Screen-and-Photo-Layout#s-6-3); no separate pages and animation versions are created for sample images and uploaded images respectively.

The same current photo set is used by the first-screen river and the second-screen timeline. Photo data should at least include a temporary identity identifier, the image source, usable dimensions and aspect ratio, and trustworthy time information (if any); when the data source is switched, the timeline and the positions of the image set are updated together with the corresponding time data, and it is not permitted to replace only the pixels while continuing to use the fictional time coordinates of the sample images.

Local photos likewise retain their original aspect ratio and are subject to the unified visual area and maximum width/height constraints; no visible fixed-ratio outer frame is used to create whitespace.

Data source switching should take place after the images are ready and available, adopting as restrained a transition or smooth reflow as possible, avoiding clearing, flicker and abrupt jumps while the user is browsing or operating the timeline; the specific interaction timing is still to be verified by prototype.

<a id="s-9-2"></a>

## 9.2 Local Processing and Lifecycle

User images are read, parsed and displayed only locally in the browser; they are not uploaded to a server, no registration is required, no cloud storage is established, and the original photo files are not modified.

The current default is page-session in-memory state: the photos selected by the user are retained while this page is open; after a refresh or close, the website's default sample set can be restored; persistence across visits is not promised, and nothing is actively saved to localStorage, IndexedDB or a backend.

Provide the "恢复默认示例图" (restore default sample images) and "清除当前本地照片" (clear current local photos) capabilities, and promptly release temporary preview resources that are no longer in use.

The interface must clearly indicate that photos are processed only locally and will not be uploaded, and when they will be cleared; a temporary browser preview is not described as persistent secure storage.

Photo capture times come preferentially from local metadata that can be reliably parsed; unknown times must be explicitly marked or handled separately; time must not be invented for visual effect, and the original time information of photos must not be modified.

Implemented local prototype (2026-10-25): selection and drop share one temporary photo source with the river, gathering, tuner and closure. Images are prepared before merging them into the current source. Unchanged river and collection image nodes are retained. Remaining samples keep explicitly fictional dates; local collections use their own capture dates or an explicit unknown-time group. Mixed-source labels distinguish both kinds. The native browser decoder supplies the original dimensions; equal-area sizing with maximum width/height limits preserves aspect ratios. Unsupported or corrupt images are skipped with an explicit status, and a completely unsuccessful selection retains the previous source. No image is uploaded, transcoded, edited or persisted. Later selections keep earlier local preview URLs alive. Reset and page exit revoke all accumulated object URLs; a restored cached page returns to the supplied examples.

Owner entrance correction (2026-10-25): the local-photo title, actions and hint also enter through restrained opacity and upward motion during late gathering (75–100% in this prototype), using raw scroll progress so settlement tolerance does not cause a sudden visual jump. The existing stable interaction interval still governs input availability. Reduced motion retains static positioning.

The local experience now shares the timeline text exit: it remains visible while the parent fades through exit progress 8–30%, rather than disappearing when interaction stops at 8%. The inert scene releases input as the fade begins; reversing restores the same continuous state.

The local-photo chooser and restore action now use rounded corners and small inline SVG controls. The browser-only privacy explanation is a floating hint on chooser hover or keyboard focus, associated with the native input through aria-describedby, instead of permanent inline prose. The footer privacy disclosure remains available. The tooltip does not change layout or intercept the file chooser.

The owner explicitly allowed browser-local capture-date reading. A small read-only parser reads EXIF DateTimeOriginal from JPEG APP1, PNG eXIf and WebP EXIF containers, accepting a validated camera calendar day without inventing a timezone or using file-modification time. Parsing inspects at most 512 container chunks and EXIF payloads up to 1 MiB; other metadata representations remain unknown. Truncated, invalid or missing dates become the explicit unknown-time group. This narrow native implementation avoids adding an entire metadata dependency for a single field; it is not a general EXIF implementation.

The supplied 25 WebP images remain the complete default sample pool, with the five separately labeled fictional sample dates. The owner did not approve arbitrary local-file count or size caps; none are imposed by this prototype. Browser decoding capacity, extreme aspect ratios, broader metadata compatibility and the visual quality of source replacement still require production validation.

---

[10 Timeline Exploration](10-Timeline-Exploration) · [Home](Home) · [12 Design System](12-Design-System)
