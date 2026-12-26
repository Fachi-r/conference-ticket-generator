<script lang="ts">
  import "@fontsource-variable/inconsolata";
  import { tick } from "svelte";

  // Form state
  let form = $state({
    name: "",
    email: "",
    github: "",
    avatar: "",
  });

  // Error state
  let errors = $state({
    name: "",
    email: "",
    github: "",
    avatar: "",
  });

  // UI state
  let isValid = $state(false);
  let avatarInput = $state<HTMLInputElement | null>(null);
  let headingEl = $state<HTMLHeadingElement | null>(null);

  const allowedTypes = ["image/png", "image/jpeg", "image/jpg"];
  const defaultUploadImage = "images/icon-upload.svg";

  type TextFieldKey = keyof typeof form;

  const textFields: Array<{
    key: TextFieldKey;
    id: string;
    label: string;
    type: "text" | "email";
    placeholder?: string;
  }> = [
    { key: "name", id: "fullname", label: "Full Name", type: "text" },
    {
      key: "email",
      id: "email",
      label: "Email Address",
      type: "email",
      placeholder: "example@email.com",
    },
    {
      key: "github",
      id: "github",
      label: "GitHub Username",
      type: "text",
      placeholder: "@yourusername",
    },
  ];

  function removeImg() {
    form.avatar = "";
    errors.avatar = "";
    if (avatarInput) avatarInput.value = "";
  }

  function openFilePicker() {
    avatarInput?.click();
  }

  function validateForm(): boolean {
    // Reset text errors
    errors.name = "";
    errors.email = "";
    errors.github = "";
    let valid = true;

    // Name validation
    if (!form.name.trim()) {
      errors.name = "Full Name is required.";
      valid = false;
    } else if (form.name.trim().length < 2) {
      errors.name = "Name must be at least 2 characters.";
      valid = false;
    }

    // Email validation
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!form.email.trim()) {
      errors.email = "Email Address is required.";
      valid = false;
    } else if (!emailRegex.test(form.email.trim())) {
      errors.email = "Please enter a valid email address.";
      valid = false;
    }

    // GitHub validation (strip optional leading '@' for UX)
    const githubValue = form.github.trim().replace(/^@/, "");
    const githubRegex = /^[a-zA-Z0-9](?:[a-zA-Z0-9]|-(?=[a-zA-Z0-9])){0,38}$/;
    if (!githubValue) {
      errors.github = "GitHub Username is required.";
      valid = false;
    } else if (!githubRegex.test(githubValue)) {
      errors.github = "Please provide a valid GitHub username.";
      valid = false;
    } else {
      form.github = githubValue;
    }

    // Avatar validation (ensure one is actually present at submit time)
    if (!form.avatar) {
      errors.avatar = "Please upload an avatar.";
      valid = false;
    }

    return valid;
  }

  async function handleSubmit(e: SubmitEvent) {
    e.preventDefault();
    e.stopPropagation();

    if (validateForm()) {
      isValid = true;
      await tick();
      headingEl?.focus();
    }
  }

  function handleUpload(event: Event & { currentTarget: EventTarget & HTMLInputElement }) {
    const files = event.currentTarget.files;
    if (!files || files.length === 0) return;

    const file = files[0];

    // 1. Validate Type
    if (!allowedTypes.includes(file.type)) {
      errors.avatar = "Only JPG and PNG images are allowed.";
      return;
    }

    // 2. Validate Size (5MB)
    const MAX_SIZE = 5 * 1024 * 1024;
    if (file.size > MAX_SIZE) {
      errors.avatar = "File too large. Please upload a photo under 5MB.";
      return;
    }

    // Clear error and save file if valid
    errors.avatar = "";

    const reader = new FileReader();
    reader.addEventListener("load", () => {
      form.avatar = reader.result as string;
    });
    reader.readAsDataURL(file);
  }
</script>

<div class="background">
  <!-- Background -->
  <picture>
    <source srcset="images/background-desktop.png" media="(width >= 1080px)" />
    <source srcset="images/background-tablet.png" media="(width >= 720px)" />
    <img class="background-image" src="images/background-mobile.png" alt="" aria-hidden="true" />
  </picture>
  <!-- squiggly top -->
  <img
    class="squiggly-line top"
    src="images/pattern-squiggly-line-top.svg"
    alt=""
    aria-hidden="true"
  />
  <!-- squiggly bottom -->
  <picture>
    <source srcset="images/pattern-squiggly-line-bottom-desktop.svg" media="(width >= 1080px)" />
    <img
      class="squiggly-line bottom"
      src="images/pattern-squiggly-line-bottom-mobile-tablet.svg"
      alt=""
      aria-hidden="true"
    />
  </picture>

  <!--patterns -->
  <div class="patterns">
    <div class="pattern-circle">
      <img src="images/pattern-circle.svg" alt="" aria-hidden="true" />
    </div>
    <div class="pattern-circle">
      <img src="images/pattern-circle.svg" alt="" aria-hidden="true" />
    </div>
  </div>
</div>

<main>
  <div class="logo">
    <img src="images/logo-full.svg" alt="Coding Conf Logo" />
  </div>

  <!-- Focusable heading with live region announcement -->
  <h1 bind:this={headingEl} tabindex="-1" aria-live="polite" class="heading">
    {#if !isValid}
      Your Journey to Coding Conf 2025 Starts Here!
    {:else}
      Congrats, <span>{form.name}</span>! Your ticket is ready.
    {/if}
  </h1>

  <p class={["subtitle", { isValid }]}>
    {#if !isValid}
      Secure your spot at next year's biggest coding conference.
    {:else}
      We've emailed your ticket to <br />
      <span>{form.email}</span> and will send updates in the run up to the event.
    {/if}
  </p>

  {#if !isValid}
    <form onsubmit={handleSubmit} novalidate>
      <p id="avatar-label" class="label">Upload Avatar</p>

      <!-- Non-interactive wrapper container -->
      <div class={["upload-container", { "error-input": errors.avatar }]}>
        <input
          bind:this={avatarInput}
          id="avatar"
          type="file"
          accept={allowedTypes.join(", ")}
          aria-hidden="true"
          tabindex="-1"
          style:display="none"
          onchange={handleUpload}
        />

        {#if !form.avatar}
          <!-- Single native button when empty (handles Enter & Space automatically) -->
          <button
            type="button"
            class="upload-trigger"
            aria-labelledby="avatar-label"
            aria-describedby="avatar-hint"
            onclick={openFilePicker}
          >
            <span class="avatar-container">
              <img src={defaultUploadImage} class="default" alt="" aria-hidden="true" />
            </span>
            <span>Drag and drop or click to upload</span>
          </button>
        {:else}
          <!-- Separate preview and sibling action buttons when uploaded -->
          <div class="avatar-container active">
            <img src={form.avatar} alt="Uploaded avatar preview" />
          </div>

          <div class="flex">
            <button type="button" class="btn" onclick={removeImg}>Remove image</button>
            <button type="button" class="btn" onclick={openFilePicker}>Change image</button>
          </div>
        {/if}
      </div>

      <small
        id="avatar-hint"
        class={{ error: errors.avatar }}
        role={errors.avatar ? "alert" : undefined}
      >
        {errors.avatar || "Upload your photo (JPG or PNG, max size: 5MB)."}
      </small>

      {#each textFields as field (field.key)}
        {const error = $derived(errors[field.key])}
        {const errorId = $derived(`${field.id}-error`)}

        <label for={field.id}>{field.label}</label>
        <input
          bind:value={form[field.key]}
          id={field.id}
          type={field.type}
          placeholder={field.placeholder}
          aria-invalid={error ? "true" : undefined}
          aria-describedby={error ? errorId : undefined}
          class={{ "error-input": error }}
        />
        {#if error}
          <small id={errorId} class="error" role="alert">
            {error}
          </small>
        {/if}
      {/each}

      <button type="submit" class="submit-button">Generate My Ticket</button>
    </form>
  {:else if isValid && form.avatar && !errors.avatar}
    <div class="ticket">
      <div class="details">
        <div class="header flex">
          <img src="images/logo-mark.svg" alt="" aria-hidden="true" />
          <div class="stack">
            <p class="org">Coding Conf</p>
            <p class="details">Jan 31, 2025 / Austin, TX</p>
          </div>
        </div>
        <div class="footer flex">
          <div class="avatar-container">
            <img src={form.avatar} alt="{form.name}'s avatar" />
          </div>
          <div class="stack">
            <p class="name">{form.name}</p>
            <p class="github flex">
              <img src="images/icon-github.svg" alt="" aria-hidden="true" />
              @{form.github}
            </p>
          </div>
        </div>
      </div>
      <div class="tail">#{Math.floor(Math.random() * 100000)}</div>
    </div>
  {/if}
</main>

<footer class="attribution">
  Challenge by <a href="https://frontendmentor.io">Frontend Mentor</a>. Coded by
  <a href="https://github.com">Fachi-r</a>.
</footer>
