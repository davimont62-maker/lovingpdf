<template>
  <section class="editor-page">
    <div class="container">
      <div class="section-heading left-aligned">
        <p class="eyebrow">PDF editor</p>
        <h1>Main editor workspace</h1>
        <p>The toolbar, page strip, and property panel below give your backend developer a clear frontend frame for the main editing engine.</p>
      </div>

      <div class="editor-shell">
        <aside class="editor-sidebar glass-panel">
          <h2>Tools</h2>
          <button type="button" class="editor-tool active">Select</button>
          <button type="button" class="editor-tool">Text</button>
          <button type="button" class="editor-tool">Draw</button>
          <button type="button" class="editor-tool">Highlight</button>
          <button type="button" class="editor-tool">Shapes</button>
          <button type="button" class="editor-tool">Signature</button>
          <button type="button" class="editor-tool">Image</button>
          <button type="button" class="editor-tool">Link</button>
          <button type="button" class="editor-tool">Redaction</button>
        </aside>

        <div class="editor-canvas glass-panel">
          <div class="editor-toolbar">
            <button type="button" class="button button-light button-small">Undo</button>
            <button type="button" class="button button-light button-small">Redo</button>
            <button type="button" class="button button-light button-small">Add Page</button>
            <button type="button" class="button button-primary button-small">Save PDF</button>
          </div>

          <div class="editor-document">
            <div class="editor-page-sheet">
              <div class="editor-text-block">Add text, comments, annotations, and interactive form fields here.</div>
              <div class="editor-highlight-block" />
              <div class="editor-signature-block">Signature field</div>
            </div>
          </div>
        </div>

        <aside class="editor-sidebar glass-panel">
          <h2>Properties</h2>
          <div class="property-card">
            <strong>Selected layer</strong>
            <p>Text annotation</p>
          </div>
          <div class="property-card">
            <strong>Page controls</strong>
            <p>Rotate, reorder, delete, insert blank page, protect file.</p>
          </div>
          <div class="property-card">
            <strong>Form tools</strong>
            <p>Text fields, checkboxes, radios, dropdowns, dates, signatures.</p>
          </div>
        </aside>
      </div>
    </div>
  </section>
</template>
