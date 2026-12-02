# SamurAIGPT/Vibe-Workflow / packages/workflow-builder/src/components/UploadNode.jsx

[Pinned source](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx)

Git blob `3686f752bee42b85e5c49de98d40806420e788c9` · partial · 294 source lines

Pending or unresolved evidence is listed in [the separate review file](../unverified-and-errors.md).

- [Lines 1–40](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L1-L40) · verified
  - [Line 22](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L22) · This function handles file uploads from drag-and-drop or file input elements.
  - [Line 25](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L25) · It checks if files are being dragged and dropped onto the element.
  - [Line 35](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L35) · It determines the acceptable file types based on the upload type (image, video, audio).
- [Lines 41–80](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L41-L80) · verified
  - [Line 43](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L43) · Determines the type of file based on its MIME type.
  - [Line 46](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L46) · Displays an error message if the uploaded file type is not accepted.
  - [Line 64](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L64) · Tracks the upload progress and updates the UI accordingly.
- [Lines 91–100](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L91-L100) · verified
  - [Line 93](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L93) · This function handles text changes in an input field, updating the form values with the new text.
  - [Line 95](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L95) · It updates the 'prompt' field in the form values with the current text value from the input field.
  - [Line 98](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L98) · This function handles changes in a checkbox input, updating the form values with the new boolean value.
- [Lines 101–120](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L101-L120) · verified
  - [Line 104](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L104) · Determines the key based on the acceptType, setting it to 'image_url', 'video_url', or 'audio_url'.
  - [Line 105](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L105) · Updates the formValues state by setting the value of the determined key to null.
  - [Line 118](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L118) · Sets the value of 'image_url' to the current image_url from formValues if it exists, otherwise null.
- [Lines 121–160](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L121-L160) · verified
  - [Line 123](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L123) · The code sets the output type to 'video_url' when the acceptType is 'video'.
  - [Line 143](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L143) · The code sets up an event listener for when the image has loaded.
  - [Line 152](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L152) · The code fetches the image metadata using a HEAD request to get the content length.
- [Lines 161–180](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L161-L180) · verified
  - [Line 163](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L163) · The code updates the image metadata by setting the size to null.
  - [Line 170](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L170) · The code converts the previous form values to a JSON string for comparison.
  - [Line 172](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L172) · The code checks if the previous and current form values are the same and returns if they are.
- [Lines 181–190](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L181-L190) · verified
  - [Line 186](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L186) · Checks if any of the file URLs (image, video, audio) are present in the form values.
  - [Line 187](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L187) · Creates a reference to a textarea element.
  - [Line 189](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L189) · Sets up a side effect that runs when the component mounts or any of the dependencies change.
- [Lines 211–220](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L211-L220) · verified
  - [Line 211](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L211) · The component is styled to be centered and full-screen with a relative positioning.
  - [Line 212](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L212) · The component handles drag-and-drop events using custom handlers.
  - [Line 214](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L214) · The component conditionally renders content based on the uploading state.
- [Lines 221–230](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L221-L230) · verified
  - [Line 225](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L225) · The code includes a component named VideoPlayer.
  - [Line 226](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L226) · The video URL is dynamically set from formValues.
  - [Line 227](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L227) · The video player has a specific accent color set.
- [Lines 241–280](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L241-L280) · verified
  - [Line 242](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L242) · Displays the width and height of an image.
  - [Line 256](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L256) · Renders an audio player component.
  - [Line 269](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L269) · Displays a close button for removing data.
- [Lines 281–294](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L281-L294) · verified
  - [Line 281](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L281) · Sets the file input's accept attribute based on the acceptType prop.
  - [Line 282](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L282) · Hides the label element by applying a 'hidden' class.
  - [Line 283](https://github.com/SamurAIGPT/Vibe-Workflow/blob/c65ce897e82bf73659c2725528c8492cd609d831/packages/workflow-builder/src/components/UploadNode.jsx#L283) · Binds the handleFileUpload function to the file input's onChange event.
