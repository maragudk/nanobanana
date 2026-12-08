# Diary: Move the CLI to Nano Banana 3

Google released Nano Banana 3 (`gemini-nano-banana-3`) on 2026-12-08. The CLI hard-coded Nano Banana 2.1 (`gemini-nano-banana-2.1`). The goal is to make the CLI use only Nano Banana 3, and to regenerate the README logo with it.

## Step 1: Switch the model and verify it against the live API

**Author:** main

### Prompt Context

**Verbatim prompt:** Make the CLI work with just Nanobanana 3 (https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) and generate a new logo with it for the readme. Commit and push to main when you're done.
Follow-up: "You can remove support for the old models entirely."
**Interpretation:** Replace the model ID, adapt the flags to what Nano Banana 3 accepts, and refresh the README images with the new model.
**Inferred intent:** One model, the newest, with nothing left that refers to 2.1.

### What I did
- `/internal/nanobanana/client.go`: the `model` constant is now `gemini-nano-banana-3`.
- `/main.go`: `-size` now also accepts `8K`.
- `/main_test.go` and `/internal/nanobanana/client_test.go`: updated for the new model path and the 8K size.
- `/README.md`: new model name, paid-tier note, 8K, and new example dimensions.
- Regenerated `/logo.jpg`, `/architecture.jpg`, and all three images in `/examples` with the CLI itself. `/examples/nano-banana-2.1.jpg` is now `/examples/nano-banana-3.jpg`.

I checked each limit against the live API instead of the docs, because the docs page was too long to read in full:
- An invalid aspect ratio (`7:3`) returns a 400 that lists `1:1, 1:4, 1:8, 2:3, 3:2, 3:4, 4:1, 4:3, 4:5, 5:4, 8:1, 9:16, 16:9, 21:9`. That is the CLI's existing list, so it is unchanged.
- An invalid size (`16K`) returns a 400 that lists `1K, 2K, 4K, 8K, or '<width>x<height>'`.
- `-aspect 1:1 -size 8K` returned 8192x8192 in about 32 seconds, so the HTTP client needs no longer timeout.
- WebP and HEIC input images both worked, so the input format list is unchanged, even though the docs only mention PNG and JPEG.
- No flags now gives 1152x864 (4:3). With 2.1 it was 1376x768.

### Why
The docs say Nano Banana 3 adds 8K output. The API is the authority on what it accepts, and probing it cost a few cents.

### What didn't work
Nothing failed. The docs and the API disagree on input formats: the docs list only PNG and JPEG, but the API accepted WebP and HEIC.

### What I learned
The API accepts arbitrary `<width>x<height>` image sizes. The CLI does not expose that.

### What warrants review
- The README logo, diagram, and examples are new model output. Check that you like them.
- Nano Banana 3 has no free tier. A free-tier API key that worked with 2.1 will now fail.

### Future work
- The fabrik `nanobanana` skill may mention 2.1 or the 4K maximum.
- Nano Banana 3 adds transparent backgrounds, SVG output, upscaling, and masks. The CLI supports none of them yet.
