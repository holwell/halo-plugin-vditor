<script setup lang="ts">
import Vditor from "vditor";
import { computed, onMounted, onUnmounted, ref, watch } from "vue";

import "vditor/dist/index.css";

import MediaPreviewModal from "@/components/MediaPreviewModal.vue";
import SongPickerModal from "@/components/SongPickerModal.vue";
import DebugPanel from "@/model/DebugPanel.vue";
import TemplateModal from "@/model/TemplateModal.vue";
import joeProgress from "@/schema/joe-progress";
import type { Schema } from "@/type/editor";
import { defaultEditorConfig, type EditorConfig } from "@/utils/config-utils";
import { getCursor, setCursor } from "@/utils/cursor-utils";
import { addStyle } from "@/utils/dom-utils";
import { fetchAllCustomRenderScripts, fetchAllQuickInsert } from "@/utils/fetch-utils";
import { copyAsHTML } from "@/utils/html-utils";
import {
  buildGalleryMarker,
  buildMusicLink,
  buildMomentMusicMarker,
  buildSecretEditorBlock,
  decodeSecretRawForEditor,
  SECRET_EDITOR_END,
  SECRET_EDITOR_START,
  encodeSecretEditorForRaw,
  extractPendingFromRaw,
  type EditorGallery,
  type EditorSong,
} from "@/utils/marker-utils";
import {
  autoMatchTagNames,
  checkPostIsMoment,
  fetchPostTagNames,
  findOrCreateTag,
  getPostNameFromRoute,
  linkTagsInMarkdown,
  loadAllTags,
  matchLocationTags,
  plainBodyForMatch,
  pushTagAssociations,
  type TagInfo,
} from "@/utils/tag-utils";
import { quickInsertInject } from "@/utils/quick-insert-utils";
import { getOptions, renderHTMLFromMarkdownHtml } from "@/utils/vditor-utils";
import type { Attachment } from "@halo-dev/api-client";
import { VLoading } from "@halo-dev/components";
import type { AttachmentLike } from "@halo-dev/console-shared";
import juice from "juice";

const POST_API = "/apis/content.halo.run/v1alpha1/posts";

// 工具栏图标（用户提供的 SVG，统一使用 currentColor，跟随主题前景色）
const TOOLBAR_ICONS = {
  image: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 56 56">
<path d="M0 0h56v56H0z" fill="none" />
<path fill="currentColor" d="M7.715 49.574h40.57c4.899 0 7.36-2.437 7.36-7.265V13.69c0-4.828-2.461-7.265-7.36-7.265H7.715C2.84 6.426.355 8.84.355 13.69v28.62c0 4.851 2.485 7.265 7.36 7.265m31.57-21.633c-1.055-.937-2.25-1.43-3.515-1.43c-1.313 0-2.462.446-3.54 1.407l-10.593 9.469l-4.336-3.938c-.985-.867-2.04-1.336-3.164-1.336c-1.032 0-2.04.446-3 1.313L4.129 39.73V13.88c0-2.438 1.312-3.68 3.656-3.68h40.43c2.32 0 3.656 1.242 3.656 3.68v25.875Zm-21.469.258c3.024 0 5.508-2.484 5.508-5.531c0-3.023-2.484-5.531-5.508-5.531c-3.046 0-5.53 2.508-5.53 5.531a5.54 5.54 0 0 0 5.53 5.531" />
</svg>`,
  music: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
<path d="M0 0h24v24H0z" fill="none" />
<g fill="none" stroke="currentColor" stroke-width="2">
<path stroke-linecap="round" stroke-linejoin="round" d="M8 18V5.716a2 2 0 0 1 1.696-1.977l9-1.385A2 2 0 0 1 21 4.331V16" />
<path d="m8 9l13-2" />
<path stroke-linecap="round" stroke-linejoin="round" d="M8 18a3 3 0 1 1-6 0c0-1.657 1.343-2 3-2s3 .343 3 2m13-2a3 3 0 1 1-6 0c0-1.657 1.343-2 3-2s3 .343 3 2" />
</g>
</svg>`,
  secret: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
<path d="M0 0h24v24H0z" fill="none" />
<g fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2">
<rect width="18" height="12" x="3" y="10" rx="2" />
<path d="M6 6a3 3 0 0 1 3-3h6a3 3 0 0 1 3 3v4H6z" />
</g>
</svg>`,
  moment: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
<path d="M0 0h24v24H0z" fill="none" />
<path fill="currentColor" d="M18.809 19.325a10 10 0 0 1-3.791 2.212a10.1 10.1 0 0 1-3.798.434C4.821 21.477.532 15.093 2.463 8.982a10.03 10.03 0 0 1 6.519-6.519a10.1 10.1 0 0 1 3.798-.434c6.399.494 10.688 6.879 8.757 12.989a10.04 10.04 0 0 1-2.728 4.307M10 19.743c2.082.572 4.13.189 6.001-.816L10 15.462Zm-5.703-5.6c.567 2.065 1.89 3.679 3.703 4.784v-6.923Zm9.701 1.318l3.706 2.14a7.93 7.93 0 0 0 2.2-4.362c.083-.535.075-.7.095-1.243ZM10 10.85v2.303l1.998 1.153L14 13.15v-2.303l-1.998-1.153Zm-5.999 1.154l6.001-3.465l-3.706-2.14a7.93 7.93 0 0 0-2.2 4.362c-.083.535-.075.7-.095 1.243M16 11.996l3.703-2.139c-.567-2.064-1.89-3.679-3.703-4.785ZM7.999 5.073L14 8.538V4.257c-2.082-.572-4.13-.189-6.001.816" />
</svg>`,
  source: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 16 16">
<path d="M0 0h16v16H0z" fill="none" />
<path fill="currentColor" d="M13.5 1h-9A2.503 2.503 0 0 0 2 3.5v2.776a4.4 4.4 0 0 1 1-.226V3.499c0-.827.673-1.5 1.5-1.5h4v11.386l1.057 1.057c.157.149.274.344.35.557H13.5c1.378 0 2.5-1.122 2.5-2.5V3.5C16 2.122 14.878 1 13.5 1M15 12.5c0 .827-.673 1.5-1.5 1.5h-4V2h4c.827 0 1.5.673 1.5 1.5zm-8.71.09c.45-.58.71-1.31.71-2.09C7 8.57 5.43 7 3.5 7S0 8.57 0 10.5S1.57 14 3.5 14c.78 0 1.51-.26 2.09-.71l2.56 2.56c.09.1.22.15.35.15s.26-.05.35-.15c.2-.19.2-.51 0-.7zM5.5 12a2.5 2.5 0 0 1-2 1a2.5 2.5 0 0 1 0-5a2.5 2.5 0 0 1 2 4" />
</svg>`,
  fullscreen: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
<path d="M0 0h24v24H0z" fill="none" />
<path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2 7V2h5m15 5V2h-5M7 22H2v-5m15 5h5v-5" />
</svg>`,
  toc: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
<path d="M0 0h24v24H0z" fill="none" />
<path fill="currentColor" d="M3 9h14V7H3zm0 4h14v-2H3zm0 4h14v-2H3zm16 0h2v-2h-2zm0-10v2h2V7zm0 6h2v-2h-2z" />
</svg>`,
  remove: `<svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
<path d="M0 0h24v24H0z" fill="none" />
<path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 6v13a2 2 0 0 0 2 2h8a2 2 0 0 0 2-2V6M4 6h16M8 6V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v1m-6 4v7m4-7v7" />
</svg>`,
};

const props = withDefaults(
  defineProps<{
    title?: string;
    raw?: string;
    content?: string;
    uploadImage?: (file: File) => Promise<Attachment>;
  }>(),
  {
    title: "",
    raw: "",
    content: "",
    uploadImage: undefined,
  },
);

const vditor = ref<Vditor>();
const vditorRef = ref();
const vditorLoaded = ref(false);
const attachmentSelectorModalShow = ref(false);
const attachmentSelectionMode = ref<"image" | "gallery">("image");
const songPickerShow = ref(false);
const songPickerMode = ref<"inline" | "moment">("inline");
// 九宫格与瞬间音乐只在内存中缓存，编辑区不显示，发布时追加到 raw 末尾
const pendingGallery = ref<EditorGallery>({ images: [] });
const pendingMomentSongs = ref<EditorSong[]>([]);
const mediaPreviewShow = ref(false);
const reopenMediaPreview = ref(false);
const isFullscreen = ref(false);
const tocVisible = ref(false);
const NARROW_SCREEN_QUERY = "(max-width: 767.98px)";
const isNarrowScreen = ref(
  typeof window !== "undefined" && (window.matchMedia?.(NARROW_SCREEN_QUERY).matches ?? false),
);
const narrowScreenMedia =
  typeof window !== "undefined" ? window.matchMedia?.(NARROW_SCREEN_QUERY) : undefined;
const handleNarrowScreenChange = (event: MediaQueryListEvent) => {
  isNarrowScreen.value = event.matches;
};
const editorConfig = ref<EditorConfig>();
// 特殊插入框， 当前支持none/tips/git
// 自定义插入
const customInsertOpen = ref(false);
const customInsertSchema = ref<Schema>(joeProgress);
let lastSelectionRange: Range | undefined = undefined;
// Image Upload
const imageUploadLock = false;
let allowImageUpload: string[] = [];
// Debug
const debugMode = ref<boolean>(false);
// 防止内部标题更新触发updateContent
const internalTitle = ref<string>("");

// 瞬间标签与位置：只在瞬间弹窗打开时匹配，raw 生成时才替换正文链接
const postName = ref(getPostNameFromRoute());
const allTags = ref<TagInfo[]>([]);
const associatedTags = ref<Set<string>>(new Set());
const matchedTags = ref<Set<string>>(new Set());
const candidateTags = ref<Set<string>>(new Set());
const locOrder = ref<string[]>([]);
const tagsLoaded = ref(false);
const isMomentPost = ref(false);
let tagAnalyzeTimer: number | null = null;
let lastSyncedTagsKey = "";
/** 标签写请求进行中：冻结面板交互，避免退出/并发导致显示与实际不一致 */
const tagPending = ref(false);

const emit = defineEmits<{
  (event: "update:raw", value: string): void;
  (event: "update:content", value: string): void;
  (event: "update", value: string): void;
  (event: "update:title", value: string): void;
}>();

// Watch Title Change
watch(
  () => props.title,
  (val) => {
    // When option disabled or nothing to update
    if (!editorConfig.value?.basic.firstH1AsTitle || internalTitle.value === val) {
      return;
    }
    // Get title
    const vdiVal = vditor.value?.getValue();
    if (vdiVal?.startsWith("# ")) {
      internalTitle.value = val;
      vditor.value?.setValue(vdiVal.replace(/# .*?\n/, `# ${val}\n`));
    }
  },
);

// Update content：编辑器里是明文，落库 raw 前自动加密，content 从密文 raw 渲染
let updateSequence = 0;
const debounceOnUpdate = async () => {
  const sequence = ++updateSequence;
  let value = vditor.value?.getValue();
  if (!value) return;
  if (editorConfig.value?.basic.firstH1AsTitle && value.startsWith("# ")) {
    const lines = value.match(/^.*/);
    if (!lines) return;
    const firstLine = lines[0];
    console.log(`title is ${firstLine.substring(2)}`);
    internalTitle.value = firstLine.substring(2);
    emit("update:title", internalTitle.value);
    value = value.substring(firstLine.length + 2);
  }

  // 只在生成 raw 时替换正文链接，编辑区始终保持用户原文。
  // 新建文章没有路由 name，暂时不做匹配/链接替换，发布后重新编辑再处理。
  if (postName.value && allTags.value.length) {
    const plain = plainBodyForMatch(value, allTags.value);
    const locationLinks = matchLocationTags(plain, allTags.value);
    value = linkTagsInMarkdown(
      plain,
      allTags.value,
      new Set(associatedTags.value),
      locationLinks,
      isMomentPost.value,
    );
  }

  const password = editorConfig.value?.security.encryptionKey || "";
  let rawValue = value;
  try {
    rawValue = await encodeSecretEditorForRaw(value, password);
  } catch (error) {
    console.error("[hs-secret] 自动加密失败", error);
  }
  if (sequence !== updateSequence) return;

  // 发布时把内存里的九宫格/瞬间音乐追加到末尾：音乐在前，九宫格在后
  const pendingMarkers: string[] = [];
  pendingMomentSongs.value.forEach((song) => pendingMarkers.push(buildMomentMusicMarker(song)));
  if (pendingGallery.value.images.length) {
    pendingMarkers.push(buildGalleryMarker({ images: pendingGallery.value.images.slice(0, 9) }));
  }
  if (pendingMarkers.length) {
    const separator = rawValue.endsWith("\n\n") ? "" : rawValue.endsWith("\n") ? "\n" : "\n\n";
    rawValue = `${rawValue}${separator}${pendingMarkers.join("\n\n")}`;
  }

  const config = editorConfig.value || defaultEditorConfig;
  const customRenders = vditor.value?.vditor?.options?.customRenders;
  let html = "";
  try {
    // 直接复用实例的 lute 引擎同步渲染，避免 Vditor.md2html 需要额外 options/动态加载脚本
    const rendered = vditor.value?.vditor?.lute?.Md2HTML(rawValue) || "";
    html = renderHTMLFromMarkdownHtml(rendered, config, customRenders);
  } catch (error) {
    console.error("[Vditor] 渲染 HTML 失败", error);
  }
  if (sequence !== updateSequence) return;

  emit("update:raw", rawValue);
  emit("update:content", html);
  emit("update", rawValue);
};

// 选取附件后处理
const attachmentSelect = (attachments: AttachmentLike[]) => {
  setCursor(lastSelectionRange);
  // Reference https://github.com/guqing/willow-mde/blob/4b8e697132f8a8f4b08dd0f92cf10d070cb26793/console/src/components/toolbar/Toolbar.vue#L104
  if (attachmentSelectionMode.value === "gallery") {
    const images: string[] = [];
    attachments.forEach((attachment) => {
      if (typeof attachment === "string") {
        images.push(attachment);
      } else if ("url" in attachment) {
        images.push(String(attachment.url));
      } else if ("spec" in attachment) {
        const { permalink } = attachment.status || {};
        if (permalink) images.push(permalink);
      }
    });
    if (!images.length) return;
    // 追加而非覆盖：保留已有图片，合并去重，最多 9 张
    const merged = [...pendingGallery.value.images, ...images].filter(
      (url, index, arr) => arr.indexOf(url) === index,
    ).slice(0, 9);
    pendingGallery.value = { images: merged };
    debounceOnUpdate();
    if (reopenMediaPreview.value) {
      reopenMediaPreview.value = false;
      mediaPreviewShow.value = true;
    }
    return;
  }
  attachments.forEach((attachment) => {
    if (typeof attachment === "string") {
      vditor.value?.insertValue(`\n\n![](${attachment})\n\n`);
    } else if ("url" in attachment) {
      vditor.value?.insertValue(`\n\n![${attachment.type}](${attachment.url})\n\n`);
    } else if ("spec" in attachment) {
      const { displayName } = attachment.spec;
      const { permalink } = attachment.status || {};
      vditor.value?.insertValue(`\n\n![${displayName}](${permalink})\n\n`);
    }
  });
};

const openAttachmentPicker = (mode: "image" | "gallery") => {
  lastSelectionRange = getCursor();
  attachmentSelectionMode.value = mode;
  attachmentSelectorModalShow.value = true;
};

const openSongPicker = (mode: "inline" | "moment") => {
  lastSelectionRange = getCursor();
  songPickerMode.value = mode;
  songPickerShow.value = true;
};

const songSearchApi = computed(
  () => editorConfig.value?.extension.searchApi || defaultEditorConfig.extension.searchApi,
);
const songResolveApi = computed(
  () => editorConfig.value?.extension.resolveApi || defaultEditorConfig.extension.resolveApi,
);

const selectSong = (song: EditorSong) => {
  if (songPickerMode.value === "moment") {
    // 瞬间音乐只进内存缓存，发布时追加到 raw 末尾
    pendingMomentSongs.value = [...pendingMomentSongs.value, song];
    debounceOnUpdate();
    if (reopenMediaPreview.value) {
      reopenMediaPreview.value = false;
      mediaPreviewShow.value = true;
    }
  } else {
    // 普通音乐：插入简短链接到光标位置，信息藏在 URL 参数里，原位渲染
    setCursor(lastSelectionRange);
    vditor.value?.insertValue(`\n\n${buildMusicLink(song)}\n\n`);
  }
  songPickerShow.value = false;
  vditor.value?.focus();
};

const openMediaPreview = () => {
  mediaPreviewShow.value = true;
};

// 从预览面板里点「添加」时，先关掉面板再开选择器，避免弹窗被面板遮住
const editGalleryFromPreview = () => {
  reopenMediaPreview.value = true;
  mediaPreviewShow.value = false;
  openAttachmentPicker("gallery");
};
const editMomentFromPreview = () => {
  reopenMediaPreview.value = true;
  mediaPreviewShow.value = false;
  openSongPicker("moment");
};

const FULLSCREEN_STYLE_ID = "plugin-vditor-fullscreen-token";

// 全屏 Token：按插件设置里的名称取对应配色变量，只在全屏容器内生效
const removeFullscreenToken = () => {
  document.getElementById(FULLSCREEN_STYLE_ID)?.remove();
};

const applyFullscreenToken = () => {
  removeFullscreenToken();
  if (!isFullscreen.value) return;
  const config = editorConfig.value?.fullscreen;
  const name = config?.activeToken?.trim();
  if (!name) return;
  const token = (config?.tokens || []).find((item) => item?.name?.trim() === name);
  const css = token?.css?.trim();
  if (!css) return;
  const style = document.createElement("style");
  style.id = FULLSCREEN_STYLE_ID;
  // Vditor 原生变量定义在 .vditor 上（会覆盖继承值），必须直接在选择器上映射；
  // 标题下边框在内容主题里是硬编码颜色，也需要显式覆盖。
  style.textContent = `
#plugin-vditor-mde.is-fullscreen {
${css}
}
#plugin-vditor-mde.is-fullscreen .vditor {
  --border-color: var(--hs-vditor-border, #d1d5da);
  --second-color: var(--hs-vditor-muted, rgba(88, 96, 105, 0.36));
  --panel-background-color: var(--hs-vditor-bg, #fff);
  --panel-shadow: var(--hs-vditor-panel-shadow, 0 1px 2px rgba(0, 0, 0, 0.2));
  --toolbar-background-color: var(--hs-vditor-toolbar-bg, #f6f8fa);
  --toolbar-icon-color: var(--hs-vditor-fg, #586069);
  --toolbar-icon-hover-color: var(--hs-vditor-link, #4285f4);
  --textarea-background-color: var(--hs-vditor-bg, #fff);
  --textarea-text-color: var(--hs-vditor-fg, #24292e);
  --resize-icon-color: var(--hs-vditor-fg, #586069);
  --resize-background-color: var(--hs-vditor-toolbar-bg, #f6f8fa);
  --resize-hover-icon-color: var(--hs-vditor-bg, #fff);
  --resize-hover-background-color: var(--hs-vditor-link, #4285f4);
  --count-background-color: var(--hs-vditor-selection, rgba(27, 31, 35, 0.05));
  --heading-border-color: var(--hs-vditor-border, #eaecef);
  --blockquote-color: var(--hs-vditor-muted, #6a737d);
  --ir-heading-color: var(--hs-vditor-fg, #660e7a);
  --ir-title-color: var(--hs-vditor-muted, #808080);
  --ir-bi-color: var(--hs-vditor-link, #0033b3);
  --ir-link-color: var(--hs-vditor-link, #008000);
  --ir-bracket-color: var(--hs-vditor-link, #0000ff);
  --ir-paren-color: var(--hs-vditor-link, #008000);
}
#plugin-vditor-mde.is-fullscreen .vditor-reset h1,
#plugin-vditor-mde.is-fullscreen .vditor-reset h2,
#plugin-vditor-mde.is-fullscreen .vditor-reset h3,
#plugin-vditor-mde.is-fullscreen .vditor-reset h4,
#plugin-vditor-mde.is-fullscreen .vditor-reset h5,
#plugin-vditor-mde.is-fullscreen .vditor-reset h6 {
  border-bottom-color: var(--hs-vditor-border, #eaecef);
}
`;
  document.head.appendChild(style);
};

// 目录（TOC）：默认不展开，切换 Vditor 原生 outline
watch(isNarrowScreen, (narrow) => {
  if (narrow && tocVisible.value) toggleToc(false);
});

const toggleToc = (force?: boolean) => {
  const internal = vditor.value?.vditor;
  if (!internal) return;
  const next = force ?? !tocVisible.value;
  tocVisible.value = next;
  internal.outline.toggle(internal, next, false);
};

const setFullscreen = (value: boolean) => {
  isFullscreen.value = value;
  if (value) {
    applyFullscreenToken();
  } else {
    removeFullscreenToken();
    // 退出全屏时收起目录，避免窄容器里残留侧栏
    if (tocVisible.value) toggleToc(false);
  }
  // Vditor 只在 window.resize 时按容器宽度重算内容居中 padding，
  // 全屏切换容器宽度变了但不会触发 resize，手动触发一次让 680 宽度生效
  requestAnimationFrame(() => window.dispatchEvent(new Event("resize")));
};

const toggleFullscreen = () => {
  setFullscreen(!isFullscreen.value);
};

/** 删除当前文章：先确认，成功后回到文章列表。 */
const deletePost = async () => {
  const name = ensurePostName();
  if (!name) {
    vditor.value?.tip("新文章尚未保存，无法删除。", 2500);
    return;
  }
  if (!window.confirm("确定删除这篇文章吗？此操作不可撤销。")) return;
  try {
    const response = await fetch(`${POST_API}/${encodeURIComponent(name)}`, {
      method: "DELETE",
      credentials: "same-origin",
    });
    if (!response.ok) {
      let detail = "";
      try {
        const body = (await response.json()) as Record<string, unknown>;
        detail = String(body?.detail || body?.title || "");
      } catch {
        // 忽略非 JSON 响应
      }
      throw new Error(detail || `请求失败（${response.status}）`);
    }
    window.location.href = "/console/posts";
  } catch (error) {
    vditor.value?.tip(
      error instanceof Error ? `删除失败：${error.message}` : "删除失败，请重试。",
      3000,
    );
  }
};

/** 点击正文两侧的留白切换全屏：普通态进入全屏，全屏态退出全屏。 */
const handleEditorBackdropClick = (event: MouseEvent) => {
  if (event.button !== 0) return;
  if (
    mediaPreviewShow.value ||
    songPickerShow.value ||
    attachmentSelectorModalShow.value ||
    customInsertOpen.value
  )
    return;
  if ((window.getSelection()?.toString() || "").length > 0) return;
  // 右侧滚动条区域留给滚动，不触发全屏切换。
  const bounds = (event.currentTarget as HTMLElement).getBoundingClientRect();
  if (bounds.right - event.clientX < 14) return;
  const target = event.target as HTMLElement | null;
  if (!target) return;
  // 这些区域自身有交互，点它们不算点击空白；其余（含正文两侧的留白）视为退出热区。
  if (
    target.closest(
      '.vditor-reset, .vditor-sv, .vditor-preview, .hs-editor-toolbar, .hs-vditor-loading, .vditor-outline, .vditor-toolbar, .vditor-panel, .vditor-hint, #vditor-debug-panel, [role="dialog"], [class*="modal"]',
    )
  )
    return;
  toggleFullscreen();
};

// 支持 ?mode=fullscreen 自动进入全屏（兼容 full-screen / fullscreen=1，以及 hash 路由参数）
const detectAutoFullscreen = () => {
  const search = window.location.search.includes("?")
    ? window.location.search
    : window.location.hash.includes("?")
      ? `?${window.location.hash.split("?")[1]}`
      : "";
  const params = new URLSearchParams(search);
  const mode = (params.get("mode") || "").toLowerCase();
  return (
    mode === "fullscreen" ||
    mode === "full-screen" ||
    (params.get("fullscreen") || "").toLowerCase() === "1"
  );
};

const removeGalleryImage = (index: number) => {
  pendingGallery.value = { images: pendingGallery.value.images.filter((_url, i) => i !== index) };
  debounceOnUpdate();
};

const removeMomentSong = (index: number) => {
  pendingMomentSongs.value = pendingMomentSongs.value.filter((_song, i) => i !== index);
  debounceOnUpdate();
};

const orderedTagNames = (): string[] => {
  const orderedLocs = locOrder.value.filter((name) => associatedTags.value.has(name));
  const rest = Array.from(associatedTags.value).filter((name) => !orderedLocs.includes(name));
  return [...orderedLocs, ...rest];
};

const analyzeTags = () => {
  const editorValue = vditor.value?.getValue() || "";
  const plain = plainBodyForMatch(editorValue, allTags.value);
  const normalMatches = autoMatchTagNames(plain, allTags.value);
  const locationMatches = matchLocationTags(plain, allTags.value);
  // 展示用 matchedTags 同时包含普通标签与位置标签，决定已关联 chip 的深色/浅色；
  // 候选行仍只放普通标签，位置保持手动输入或联想关联。
  matchedTags.value = new Set([...normalMatches, ...locationMatches].map((tag) => tag.name));
  candidateTags.value = new Set(
    normalMatches
      .map((tag) => tag.name)
      .filter((name) => !associatedTags.value.has(name)),
  );
  const missingLocOrder = allTags.value
    .filter(
      (tag) => tag.location && associatedTags.value.has(tag.name) && !locOrder.value.includes(tag.name),
    )
    .map((tag) => tag.name);
  if (missingLocOrder.length) locOrder.value = [...locOrder.value, ...missingLocOrder];
};

const scheduleTagAnalyze = () => {
  if (!mediaPreviewShow.value || !tagsLoaded.value) return;
  if (tagAnalyzeTimer !== null) window.clearTimeout(tagAnalyzeTimer);
  tagAnalyzeTimer = window.setTimeout(() => {
    tagAnalyzeTimer = null;
    analyzeTags();
  }, 400);
};

/**
 * 新建文章刚打开时路由还没有 name，保存后 Halo 才会把 name 补进路由。
 * 因此每次标签读写前都重新读取一次，不依赖初始化时的一次性快照。
 */
const ensurePostName = (): string => {
  const name = getPostNameFromRoute();
  if (name && name !== postName.value) {
    postName.value = name;
    // 之前按“无 name”加载过，强制重拉服务端关联状态，避免沿用空集合。
    tagsLoaded.value = false;
  }
  return postName.value;
};

const ensureTagStateForWrite = async (): Promise<string> => {
  const name = ensurePostName();
  if (name && !tagsLoaded.value) await ensureTagData(true);
  return name;
};

/**
 * 标签写操作的统一入口：请求期间冻结面板，成功后才落地本地状态，失败则回滚到服务端真实状态。
 * nextAssociated / nextLocOrder 为目标状态，写请求成功前绝不改动 UI。
 */
const commitTagWrite = async (
  nextAssociated: Set<string>,
  nextLocOrder: string[],
  failLabel: string,
): Promise<boolean> => {
  if (tagPending.value) return false;
  await ensureTagStateForWrite();
  if (!postName.value) {
    vditor.value?.tip("新建文章发布后再操作标签。", 2500);
    return false;
  }
  const ordered = [
    ...nextLocOrder.filter((name) => nextAssociated.has(name)),
    ...Array.from(nextAssociated).filter((name) => !nextLocOrder.includes(name)),
  ];

  tagPending.value = true;
  try {
    await pushTagAssociations(postName.value, ordered);
    // 写成功后才同步本地状态，视图像素级与服务端一致
    lastSyncedTagsKey = ordered.join("\u0000");
    associatedTags.value = nextAssociated;
    locOrder.value = nextLocOrder;
    analyzeTags();
    // 必须等正文链接替换完成（emit raw/content）后再返回，待审标签点一下即可生效。
    await debounceOnUpdate();
    return true;
  } catch (error) {
    vditor.value?.tip(
      `${failLabel}：${error instanceof Error ? error.message : "请重试"}`,
      2500,
    );
    // 失败：重新拉取两端真实状态，撤销乐观变化和挂起项
    try {
      await reloadTagStateFromServer();
    } catch {
      /* 拉取失败时保留现状，用户可重开面板再试 */
    }
    return false;
  } finally {
    tagPending.value = false;
  }
};

/** 失败回滚：从服务端重新读取标签与文章的关联状态。 */
const reloadTagStateFromServer = async () => {
  if (!postName.value) return;
  const names = await fetchPostTagNames(postName.value);
  allTags.value = await loadAllTags();
  names.forEach((name) => {
    if (!allTags.value.some((tag) => tag.name === name)) {
      const location = /^loc[_-]/i.test(name);
      const matchText = name.replace(/^loc[_-]/i, "");
      allTags.value = [
        ...allTags.value,
        {
          name,
          displayName: location ? matchText : name,
          slug: name,
          permalink: `/tags/${name}`,
          location,
          matchText,
        },
      ];
    }
  });
  associatedTags.value = new Set(names);
  locOrder.value = names.filter((name) =>
    allTags.value.some((tag) => tag.name === name && tag.location),
  );
  lastSyncedTagsKey = orderedTagNames().join("\u0000");
  candidateTags.value = new Set();
  analyzeTags();
};

const ensureTagData = async (force = false) => {
  ensurePostName();
  // 每次重新打开面板都刷新一次，避免上次读取失败后一直沿用空列表。
  if (tagsLoaded.value && !force) return;
  allTags.value = await loadAllTags();
  if (postName.value) {
    const [names, moment] = await Promise.all([
      fetchPostTagNames(postName.value),
      checkPostIsMoment(postName.value),
    ]);
    isMomentPost.value = moment;
    // 标签列表接口可能没返回某些已关联标签，补占位，保证弹窗仍能显示和取消关联
    names.forEach((name) => {
      if (!allTags.value.some((tag) => tag.name === name)) {
        const location = /^loc[_-]/i.test(name);
        const matchText = name.replace(/^loc[_-]/i, "");
        allTags.value = [
          ...allTags.value,
          {
            name,
            displayName: location ? matchText : name,
            slug: name,
            permalink: `/tags/${name}`,
            location,
            matchText,
          },
        ];
      }
    });
    associatedTags.value = new Set(names);
    locOrder.value = names.filter((name) =>
      allTags.value.some((tag) => tag.name === name && tag.location),
    );
    lastSyncedTagsKey = orderedTagNames().join("\u0000");
  }
  tagsLoaded.value = true;
  void debounceOnUpdate();
};

const associateTag = async (name: string) => {
  if (tagPending.value) return;
  if (!allTags.value.some((tag) => tag.name === name) || associatedTags.value.has(name)) return;
  const next = new Set(associatedTags.value);
  next.add(name);
  const tag = allTags.value.find((item) => item.name === name);
  const nextLocOrder =
    tag?.location && !locOrder.value.includes(name) ? [...locOrder.value, name] : [...locOrder.value];
  // 状态在写成功后由 commitTagWrite 落地；失败则回滚，期间面板冻结
  const ok = await commitTagWrite(next, nextLocOrder, "标签关联失败");
  if (ok) vditor.value?.tip("已关联并更新正文链接", 1500);
};

const unassociateTag = (name: string) => {
  if (tagPending.value) return;
  if (!associatedTags.value.has(name)) return;
  const next = new Set(associatedTags.value);
  next.delete(name);
  const nextLocOrder = locOrder.value.filter((item) => item !== name);
  void commitTagWrite(next, nextLocOrder, "取消标签失败");
};

const addTagByText = async (payload: { text: string; location: boolean }) => {
  if (tagPending.value || !payload.text.trim()) return;
  await ensureTagStateForWrite();
  if (!postName.value) {
    vditor.value?.tip("新建文章发布后再添加标签。", 2500);
    return;
  }
  tagPending.value = true;
  try {
    // 第一步：创建 / 复用标签（本身是一次写请求）
    const tag = await findOrCreateTag(payload.text, payload.location, allTags.value);
    // 第二步：把新标签关联到文章（另一次写请求）
    const next = new Set(associatedTags.value);
    next.add(tag.name);
    const nextLocOrder =
      tag.location && !locOrder.value.includes(tag.name)
        ? [...locOrder.value, tag.name]
        : [...locOrder.value];
    const ordered = [
      ...nextLocOrder.filter((name) => next.has(name)),
      ...Array.from(next).filter((name) => !nextLocOrder.includes(name)),
    ];
    await pushTagAssociations(postName.value, ordered);

    // 两步都成功，才一次性落地所有本地状态
    lastSyncedTagsKey = ordered.join("\u0000");
    allTags.value = [...allTags.value];
    associatedTags.value = next;
    locOrder.value = nextLocOrder;
    candidateTags.value = new Set(Array.from(candidateTags.value).filter((item) => item !== tag.name));
    analyzeTags();
    await debounceOnUpdate();
  } catch (error) {
    vditor.value?.tip(
      error instanceof Error ? `添加标签失败：${error.message}` : "添加标签失败。",
      2500,
    );
    try {
      await reloadTagStateFromServer();
    } catch {
      /* 拉取失败时保留现状，用户可重开面板再试 */
    }
  } finally {
    tagPending.value = false;
  }
};

/** 分类变更后，重新判定瞬间分类并重生成 raw 里的标签交叉链接。 */
const refreshTagScopeLinks = async () => {
  await ensureTagStateForWrite();
  if (!postName.value) {
    vditor.value?.tip("新建文章发布后再刷新标签链接。", 2000);
    return;
  }
  if (!allTags.value.length) allTags.value = await loadAllTags();
  try {
    isMomentPost.value = await checkPostIsMoment(postName.value);
    // 编辑区始终是纯文本；重新生成 raw 时会按最新分类决定是否带 category=moments。
    await debounceOnUpdate();
    vditor.value?.tip(
      isMomentPost.value ? "已按瞬间分类刷新标签交叉链接。" : "已按普通文章刷新标签链接。",
      1800,
    );
  } catch (error) {
    vditor.value?.tip(
      error instanceof Error ? `刷新链接失败：${error.message}` : "刷新链接失败。",
      2500,
    );
  }
};

watch(mediaPreviewShow, (open) => {
  if (open) {
    void ensureTagData(tagsLoaded.value).then(() => analyzeTags());
    return;
  }
  if (tagAnalyzeTimer !== null) {
    window.clearTimeout(tagAnalyzeTimer);
    tagAnalyzeTimer = null;
  }
});

// 找到选区所在的顶层块，便于只在块前后插标记，不碰选中内容本身
const topBlockOf = (node: Node, editor: HTMLElement): HTMLElement | null => {
  let el = node.nodeType === Node.ELEMENT_NODE ? (node as HTMLElement) : node.parentElement;
  while (el && el !== editor && el.parentElement !== editor) el = el.parentElement;
  return el && el !== editor ? el : null;
};

// 只在选区前后插 begin/end，不读取、不转换、不重写选中内容
const wrapSelectionWithSecretMarkers = (instance: NonNullable<typeof vditor.value>): boolean => {
  const selection = window.getSelection();
  if (!selection || selection.rangeCount === 0 || selection.isCollapsed) return false;
  const range = selection.getRangeAt(0);
  const mode = instance.getCurrentMode();
  const internal = instance.vditor as unknown as Record<string, { element?: HTMLElement }>;

  if (mode === "sv") {
    const sv = internal?.sv?.element;
    if (!sv || !sv.contains(range.commonAncestorContainer)) return false;
    const before = document.createRange();
    before.selectNodeContents(sv);
    before.setEnd(range.startContainer, range.startOffset);
    const through = document.createRange();
    through.selectNodeContents(sv);
    through.setEnd(range.endContainer, range.endOffset);
    const value = instance.getValue();
    const start = before.toString().length;
    const end = through.toString().length;
    const head = value.slice(0, start);
    const body = value.slice(start, end);
    const tail = value.slice(end);
    const headBreak = head && !head.endsWith("\n") ? "\n" : "";
    const tailBreak = tail && !tail.startsWith("\n") ? "\n" : "";
    instance.setValue(
      `${head}${headBreak}${SECRET_EDITOR_START}\n${body}\n${SECRET_EDITOR_END}${tailBreak}${tail}`,
    );
    return true;
  }

  const editor = internal?.[mode]?.element;
  if (!editor || !editor.contains(range.commonAncestorContainer)) return false;
  const startBlock = topBlockOf(range.startContainer, editor);
  const endBlock = topBlockOf(range.endContainer, editor);
  if (!startBlock || !endBlock) return false;

  const startMarker = document.createElement("p");
  startMarker.textContent = SECRET_EDITOR_START;
  const endMarker = document.createElement("p");
  endMarker.textContent = SECRET_EDITOR_END;

  editor.insertBefore(endMarker, endBlock.nextSibling);
  editor.insertBefore(startMarker, startBlock);

  // 让光标落在 end 之后，并触发 Vditor 重新序列化
  const after = document.createRange();
  after.setStartAfter(endMarker);
  after.collapse(true);
  selection.removeAllRanges();
  selection.addRange(after);
  instance.insertValue("");
  return true;
};

// 加密按钮：只把选中内容包成编辑器开闭块，实际加解密全自动
const markSelectionSecret = () => {
  if (!editorConfig.value?.security.encryptionKey) {
    vditor.value?.tip("请先在插件设置中填写加密密钥", 3000);
    return;
  }
  const instance = vditor.value;
  if (!instance) return;

  if (wrapSelectionWithSecretMarkers(instance)) {
    instance.tip("已标记为加密内容，保存时自动加密", 2000);
    return;
  }

  // 未选中：begin、空行、end，空行严格位于两个标记中间
  instance.insertValue(buildSecretEditorBlock(""));
  instance.tip("已在空行处插入加密块，直接输入即可", 2000);
};

const toggleSourceMode = () => {
  const currentMode = vditor.value?.getCurrentMode();
  const nextMode = currentMode === "sv" ? "ir" : "sv";
  const button = document.querySelector<HTMLButtonElement>(
    `#plugin-vditor-mde .vditor-toolbar button[data-mode="${nextMode}"]`,
  );
  if (!button) {
    vditor.value?.tip("源码模式切换失败", 2000);
    return;
  }
  setCursor(lastSelectionRange);
  button.click();
};

const handleSourceShortcut = (event: KeyboardEvent) => {
  if ((event.ctrlKey || event.metaKey) && event.key === "/") {
    event.preventDefault();
    toggleSourceMode();
    return;
  }
  if (event.key === "Escape" && isFullscreen.value) {
    // 有自己的弹窗打开时优先让弹窗处理 Esc
    if (mediaPreviewShow.value || songPickerShow.value || attachmentSelectorModalShow.value) return;
    // 全屏时这一次 Esc 只用于退出全屏，不能继续冒泡触发 Halo 的退出页面逻辑。
    event.preventDefault();
    event.stopImmediatePropagation();
    setFullscreen(false);
    return;
  }
};

onUnmounted(async () => {
  document.removeEventListener("keydown", handleSourceShortcut, true);
  narrowScreenMedia?.removeEventListener?.("change", handleNarrowScreenChange);
  removeFullscreenToken();
  document.querySelectorAll("script[id^='vditor']").forEach((el) => el.remove());
  document.querySelectorAll("link[id^='vditor']").forEach((el) => el.remove());
  if (tagAnalyzeTimer !== null) {
    window.clearTimeout(tagAnalyzeTimer);
    tagAnalyzeTimer = null;
  }
  vditorLoaded.value = false;
});

onMounted(async () => {
  document.addEventListener("keydown", handleSourceShortcut, true);
  narrowScreenMedia?.addEventListener?.("change", handleNarrowScreenChange);
  // URL 带 mode=fullscreen 时自动进入全屏（配置异步加载后由下方逻辑补上 Token）
  if (detectAutoFullscreen()) setFullscreen(true);
  // 实验性功能: 获取当前语言
  const lang = localStorage.getItem("locale") || "zh-CN";
  try {
    const response = await fetch("/apis/api.vditor.mczhengyi.top/editor-options");
    editorConfig.value = await response.json();
  } catch {
    // ignore this
    editorConfig.value = defaultEditorConfig;
  }
  if (!editorConfig.value) return;
  // 配置异步返回后，若已处于全屏则应用对应 Token
  if (isFullscreen.value) applyFullscreenToken();
  // Assign allowImage
  allowImageUpload = allowImageUpload.concat(
    editorConfig.value.extension.allowImageType.split(",").map((i) => i.trim()),
  );
  console.log("ALLOW", allowImageUpload);
  // 禁用HTML代码块隐藏
  if (editorConfig.value.basic.disableHTMLBlockPreview)
    addStyle(
      "[data-type=html-block] pre {display: block!important;}\n" +
        ".vditor-ir__node[data-type=html-block] .vditor-ir__marker {height: auto; width: auto; display: inline;}",
      "vditor-mde-hide-html",
    );
  // Debug Mode
  debugMode.value = editorConfig.value.developer.debugger;
  // Quick Insert Process
  const qil = await fetchAllQuickInsert(editorConfig.value.basic.quickInsertUrl);
  qil.forEach((q) => {
    quickInsertInject(q.inject || [], q.provider);
  });
  // Get all custom render script
  const renderScripts = await fetchAllCustomRenderScripts(editorConfig.value?.basic.customRenders);
  // Create Vditor
  vditor.value = new Vditor(
    vditorRef.value,
    getOptions({
      defaultRenderMode: editorConfig.value.basic.defaultRenderMode,
      typeWriterMode: editorConfig.value.basic.typeWriterMode,
      after: async () => {
        let content = props.raw || "";
        // 九宫格/瞬间音乐交给内存缓存管理，编辑区里不显示这些标记
        const pending = extractPendingFromRaw(content);
        content = pending.editorRaw;
        pendingGallery.value = { images: pending.galleryImages };
        pendingMomentSongs.value = pending.momentSongs;
        // raw 里是密文，加载时用设置里的密钥自动解密成编辑器明文
        const password = editorConfig.value?.security.encryptionKey || "";
        try {
          content = await decodeSecretRawForEditor(content, password);
        } catch (error) {
          console.error("[hs-secret] 自动解密失败", error);
        }
        if (editorConfig.value?.basic.firstH1AsTitle) {
          internalTitle.value = props.title;
          content = `# ${props.title}\n\n` + content;
        }
        vditor.value?.setValue(content);
        vditorLoaded.value = true;
        debounceOnUpdate();
      },
      input: () => {
        void debounceOnUpdate();
        scheduleTagAnalyze();
      },
      showAttachment: () => {
        openAttachmentPicker("image");
      },
      language: lang,
      codeBlockPreview: editorConfig.value.basic.codeBlockPreview,
      uploadImage: (files: File[]) => {
        console.log("UPLOAD IMAGE");
        if (imageUploadLock) {
          vditor.value?.tip("当前已经存在正在上传的文件，请等待上传完成", 2000);
          return;
        }

        if (files.length < 1) {
          vditor.value?.tip("未选择文件或文件无效，请重试", 2000);
          return null;
        }
        // Upload
        if (props.uploadImage) {
          vditor.value?.disabled();
          vditor.value?.tip("正在上传图片...", 2000);
          // Check image extensions
          const rest = files.filter((f) => {
            const ext = f.name.slice(f.name.lastIndexOf(".") + 1).toLowerCase();
            return allowImageUpload.indexOf(ext) !== -1;
          });
          const skipped = files.length - rest.length;
          if (skipped > 0) {
            vditor.value?.tip(`有 ${skipped} 个文件类型不被允许，已跳过`, 2000);
          }
          // Upload images
          (async () => {
            const result = await Promise.allSettled(rest.map((f) => props.uploadImage!(f)));
            let hasError = false;
            for (const r of result) {
              if (r && r.status === "rejected") {
                hasError = true;
              } else {
                const ret = r.value;
                if (ret && ret.status) {
                  vditor.value?.insertValue(`\n\n![${ret.spec.displayName}](${ret.status.permalink})\n\n`);
                }
              }
            }
            if (hasError) {
              vditor.value?.tip("图片上传完成，有文件上传失败，请检查网络", 2000);
            } else {
              vditor.value?.tip("图片上传完成", 2000);
            }
            vditor.value?.enable();
            vditor.value?.focus();
          })();
        }
        return null;
      },
      openModal: (schema: Schema) => {
        lastSelectionRange = getCursor();
        customInsertSchema.value = schema;
        customInsertOpen.value = true;
      },
      enableQuickInsert: editorConfig.value.basic.enableQuickInsert,
      quickInsertList: qil,
      config: editorConfig.value,
      customRenders: renderScripts,
      actions: [
        "desktop",
        "mobile",
        "tablet",
        "mp-wechat",
        "zhihu",
        {
          key: "mp-wechat-custom",
          text: "复制到微信公众号（测试版）",
          click: () => {
            const doc = vditor.value?.vditor.preview?.previewElement;
            if (!doc) return;
            const options = vditor.value?.vditor.options;
            if (!options) return;
            // Load vditor css file
            const cdn = options.cdn;
            const themePath = options.preview?.theme?.path || `${cdn}/dist/css/content-theme`;
            const theme = options.preview?.theme?.current || "light";
            const hljsTheme = options.preview?.hljs?.style || "github";
            const css = [
              `${cdn}/dist/index.css`,
              `${themePath}/${theme}.css`,
              `${cdn}/dist/js/highlight.js/styles/${hljsTheme}.min.css`,
              `${cdn}/dist/js/katex/katex.min.css`,
            ];
            Promise.all(css.map((url) => fetch(url).then((res) => res.text()))).then((contentList) => {
              let css = "";
              contentList.forEach((content) => (css += content + "\n\n"));
              doc.querySelectorAll(".katex-html .base").forEach((item: Element) => {
                (item as HTMLElement).style.display = "initial";
              });
              const html = juice(`<div class="vditor-reset">${doc.innerHTML}</div>`, {
                extraCss: css,
              });
              copyAsHTML(html).then(() => {
                vditor.value?.tip("已复制，部分样式可能会丢失！", 2000);
              });
            });
          },
        },
      ],
    }),
  );
});

const update = (val: string | null) => {
  setCursor(lastSelectionRange);
  if (!val) {
    vditor.value?.tip("未知错误，插入失败", 3000);
  } else {
    vditor.value?.focus();
    vditor.value?.insertValue(`${val}`);
  }
  customInsertOpen.value = false;
};
</script>

<template>
  <div
    id="plugin-vditor-mde"
    :class="{ h1AsTitle: editorConfig?.basic.firstH1AsTitle, 'is-fullscreen': isFullscreen }"
    @click="handleEditorBackdropClick"
  >
    <VLoading v-if="!vditorLoaded" class="hs-vditor-loading" />
    <DebugPanel v-if="debugMode" :config="editorConfig" :vditor="vditor" :cursor="lastSelectionRange" />
    <div id="vditor" ref="vditorRef"></div>

    <div class="hs-editor-toolbar" aria-label="编辑器工具栏">
      <button type="button" title="插入图片" @click="openAttachmentPicker('image')">
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.image"></span>
        <span class="hs-toolbar-label" aria-hidden="true">图片</span>
      </button>
      <button type="button" title="插入音乐播放器" @click="openSongPicker('inline')">
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.music"></span>
        <span class="hs-toolbar-label" aria-hidden="true">音乐</span>
      </button>
      <button type="button" title="将选中内容标记为加密（保存时自动加密）" @click="markSelectionSecret">
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.secret"></span>
        <span class="hs-toolbar-label" aria-hidden="true">加密</span>
      </button>
      <button type="button" title="管理九宫格图片与瞬间音乐" @click="openMediaPreview">
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.moment"></span>
        <span class="hs-toolbar-label" aria-hidden="true">瞬间</span>
      </button>
      <button type="button" title="切换源码模式（Ctrl+/）" @click="toggleSourceMode">
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.source"></span>
        <span class="hs-toolbar-label" aria-hidden="true">源码</span>
      </button>
      <button
        v-show="!isNarrowScreen"
        type="button"
        :title="tocVisible ? '收起目录' : '展开目录'"
        :class="{ 'is-active': tocVisible }"
        @click="toggleToc()"
      >
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.toc"></span>
        <span class="hs-toolbar-label" aria-hidden="true">目录</span>
      </button>
      <button type="button" :title="isFullscreen ? '退出全屏（Esc）' : '全屏编辑'" @click="toggleFullscreen">
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.fullscreen"></span>
        <span class="hs-toolbar-label" aria-hidden="true">全屏</span>
      </button>
      <button
        type="button"
        class="is-danger"
        title="删除文章"
        :disabled="!postName || tagPending"
        @click="deletePost"
      >
        <span class="hs-toolbar-icon" aria-hidden="true" v-html="TOOLBAR_ICONS.remove"></span>
        <span class="hs-toolbar-label" aria-hidden="true">删除</span>
      </button>
    </div>

    <TemplateModal
      :open="customInsertOpen"
      :schema="customInsertSchema"
      @close="customInsertOpen = false"
      @done="update"
    />
    <SongPickerModal
      :open="songPickerShow"
      :search-api="songSearchApi"
      :resolve-api="songResolveApi"
      @close="songPickerShow = false"
      @select="selectSong"
    />
    <MediaPreviewModal
      :open="mediaPreviewShow"
      :gallery-images="pendingGallery.images"
      :moment-songs="pendingMomentSongs"
      :all-tags="allTags"
      :associated-names="Array.from(associatedTags)"
      :matched-names="Array.from(matchedTags)"
      :candidate-names="Array.from(candidateTags)"
      :loc-order="locOrder"
      :post-name="postName"
      :pending="tagPending"
      @close="mediaPreviewShow = false"
      @edit-gallery="editGalleryFromPreview"
      @edit-moment="editMomentFromPreview"
      @remove-gallery="removeGalleryImage"
      @remove-moment="removeMomentSong"
      @associate="associateTag"
      @unassociate="unassociateTag"
      @add-by-text="addTagByText"
      @refresh-scopes="refreshTagScopeLinks"
    />

    <AttachmentSelectorModal
      v-model:visible="attachmentSelectorModalShow"
      :accepts="['image/*']"
      :max="attachmentSelectionMode === 'gallery' ? 9 : 20"
      @select="attachmentSelect"
    />
  </div>
</template>

<style>
#plugin-vditor-mde {
  position: relative;
  display: flex;
  flex-direction: column;
  min-height: 100%;
}

/* 全屏 = 非全屏布局 + 放大，只改定位与底色，其余全部复用非全屏样式 */
#plugin-vditor-mde.is-fullscreen {
  position: fixed;
  inset: 0;
  /* 低于所有弹窗层级（我们的 2050/2200、Halo 的 2000/9999+），保证全屏下弹窗仍可操作 */
  z-index: 1990;
  min-height: 0;
  background: var(--hs-vditor-bg, var(--halo-surface, #fff));
}

#plugin-vditor-mde.is-fullscreen #vditor {
  flex: 1 1 auto;
  height: auto;
}

/* 与主题一致的字体策略（苹方优先），只换字体、不改布局 */
#plugin-vditor-mde.is-fullscreen .vditor-reset {
  font-family: var(
    --hs-vditor-font-family,
    "PingFang SC",
    system-ui,
    -apple-system,
    "Segoe UI",
    "Microsoft YaHei",
    sans-serif
  );
}

/* 滚动条美化：只改外观，不改变原有滚动位置与布局 */
#plugin-vditor-mde ::-webkit-scrollbar {
  width: 10px;
  height: 10px;
}

#plugin-vditor-mde ::-webkit-scrollbar-track {
  background: transparent;
}

#plugin-vditor-mde ::-webkit-scrollbar-thumb {
  background: var(--hs-vditor-scrollbar, var(--hs-vditor-border, rgba(0, 0, 0, 0.2)));
  border: 2px solid transparent;
  border-radius: 8px;
  background-clip: padding-box;
}

#plugin-vditor-mde ::-webkit-scrollbar-thumb:hover {
  background: var(--hs-vditor-link, #3478cd);
  border: 2px solid transparent;
  border-radius: 8px;
  background-clip: padding-box;
}

#plugin-vditor-mde ::-webkit-scrollbar-corner {
  background: transparent;
}

#plugin-vditor-mde .vditor-reset {
  scrollbar-width: thin;
  scrollbar-color: var(--hs-vditor-scrollbar, var(--hs-vditor-border, rgba(0, 0, 0, 0.2)))
    transparent;
}

#plugin-vditor-mde .hs-vditor-loading {
  min-height: 480px;
}

#plugin-vditor-mde #vditor {
  flex: 1 1 auto;
  min-height: 320px;
}

/* outline 默认由 Vditor 自身控制（初始 display:none，toggle 时设 block），不能用 !important 隐藏 */
#plugin-vditor-mde .vditor-toolbar,
#plugin-vditor-mde .vditor-counter,
#plugin-vditor-mde .vditor-preview {
  display: none !important;
}

/* 删除按钮：危险操作用红色，禁用时不强调 */
#plugin-vditor-mde .hs-editor-toolbar button.is-danger {
  color: #dc2626;
}

#plugin-vditor-mde .hs-editor-toolbar button.is-danger:hover:not(:disabled) {
  background: rgba(220, 38, 38, 0.1);
}

#plugin-vditor-mde .hs-editor-toolbar button.is-danger:disabled {
  color: var(--hs-vditor-muted, rgba(88, 96, 105, 0.36));
}

/* 目录激活时按钮高亮 */
.hs-editor-toolbar button.is-active {
  background: var(--hs-vditor-selection, var(--halo-fill, rgba(0, 0, 0, 0.08)));
}

/* 目录面板宽度与配色，跟随 Token */
#plugin-vditor-mde .vditor-outline {
  width: 220px;
  background: var(--hs-vditor-toolbar-bg, var(--panel-background-color, #fff));
  color: var(--hs-vditor-fg, inherit);
  border-right: 1px solid var(--hs-vditor-border, var(--border-color, #e5e7eb));
}

.hs-editor-toolbar {
  position: sticky;
  bottom: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 6px;
  padding: 8px;
  border-top: 1px solid var(--hs-vditor-border, var(--halo-divider, #e5e7eb));
  background: var(--hs-vditor-toolbar-bg, var(--halo-surface, #fff));
  color: var(--hs-vditor-fg, inherit);
}

.hs-editor-toolbar button {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  box-sizing: border-box;
  width: 44px;
  height: 46px;
  padding: 0;
  border: 1px solid var(--hs-vditor-border, var(--halo-divider, #d1d5db));
  border-radius: 8px;
  background: var(--hs-vditor-toolbar-bg, var(--halo-surface, #fff));
  color: var(--hs-vditor-fg, inherit);
  font-size: 18px;
  line-height: 1;
  cursor: pointer;
}

.hs-editor-toolbar .hs-toolbar-label {
  font-size: 10px;
  line-height: 1.1;
  white-space: nowrap;
}

/* 全屏模式只保留图标，工具栏回到紧凑的一行 */
#plugin-vditor-mde.is-fullscreen .hs-editor-toolbar button {
  flex-direction: row;
  gap: 0;
  width: 34px;
  height: 34px;
  border-radius: 50%;
}

#plugin-vditor-mde.is-fullscreen .hs-toolbar-label {
  display: none;
}

.hs-editor-toolbar .hs-toolbar-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1em;
  height: 1em;
  line-height: 0;
}

.hs-editor-toolbar .hs-toolbar-icon svg {
  display: block;
  width: 100%;
  height: 100%;
}

.hs-editor-toolbar button:hover:not(:disabled) {
  background: var(--hs-vditor-selection, var(--halo-fill, rgba(0, 0, 0, 0.05)));
}

.hs-editor-toolbar button:disabled {
  opacity: 0.55;
  cursor: wait;
}

#plugin-vditor-mde ol {
  list-style: decimal;
}

/** Fix Link color in wysiwyg mode */

#plugin-vditor-mde a {
  color: var(--hs-vditor-link, #3478cd);
}

/** Fix content was covered by vditor panel in wysiwyg mode  */
#plugin-vditor-mde button,
#plugin-vditor-mde input {
  line-height: normal;
}

.insert-modals label {
  width: 100%;
  display: flex;
}

.insert-modals label span {
  width: 60px;
  text-align: right;
}

.insert-modals select {
  border: 1px solid #cccccc;
  border-radius: 3px;
  padding-top: 8px;
  padding-bottom: 8px;
  margin-left: 10px;
  flex: 1;
}

.insert-modals textarea {
  border: 1px solid #cccccc;
  border-radius: 3px;
  margin-left: 10px;
  flex: 1;
}

.insert-modals input[type="text"] {
  border: 1px solid #cccccc;
  border-radius: 3px;
  margin-left: 10px;
  flex: 1;
  padding: 8px 10px;
}

/* title */
#plugin-vditor-mde.h1AsTitle .vditor-ir h1:first-child::before,
#plugin-vditor-mde.h1AsTitle .vditor-wysiwyg h1:first-child::before {
  content: "T";
}

#plugin-vditor-mde.h1AsTitle .vditor-ir h1:first-child,
#plugin-vditor-mde.h1AsTitle .vditor-wysiwyg h1:first-child {
  border-bottom: 2px solid var(--hs-vditor-border, var(--heading-border-color, #eaecef));
  color: var(--hs-vditor-fg, #333333);
  text-align: left;
  text-decoration: none;
  font-size: 2rem;
  background: none;
}

/**
 Fix compatible issues with docsme.
 https://github.com/justice2001/halo-plugin-vditor/issues/38
*/
#plugin-vditor-mde code[class*="language-"],
#plugin-vditor-mde pre[class*="language-"] {
  color: #000000;
}

/* 去掉 Vditor 跟随光标的浮动工具条（删除/上移/下移等），保持编辑区干净 */
#plugin-vditor-mde .vditor-panel.vditor-panel--none {
  display: none !important;
}

/*
 * Vditor 默认在 pre.vditor-reset 上写内联 padding 做 680px 居中，
 * 左右“留白”其实都在内容区内部，滚动条也贴着内容区，无法做点击热区。
 * 这里改为：外层 .vditor-wysiwyg 负责滚动（滚动条贴最右），
 * 内层 .vditor-reset 定宽居中，两侧留出固定间隙供点击切换全屏。
 */
#plugin-vditor-mde .vditor-wysiwyg,
#plugin-vditor-mde .vditor-ir {
  box-sizing: border-box;
  overflow-y: auto;
  overflow-x: hidden;
  min-height: 0;
}

#plugin-vditor-mde .vditor-wysiwyg pre.vditor-reset,
#plugin-vditor-mde .vditor-ir pre.vditor-reset {
  box-sizing: border-box;
  width: calc(100% - 48px) !important;
  max-width: 680px !important;
  height: auto !important;
  min-height: 100%;
  margin: 0 auto !important;
  /* 覆盖 Vditor resize 写入的内联水平 padding */
  padding-left: 0 !important;
  padding-right: 0 !important;
}

/* 源码模式与正常编辑模式同宽同留白，滚动仍由 textarea 自身承担 */
#plugin-vditor-mde .vditor-ir .vditor-sv {
  box-sizing: border-box;
  width: calc(100% - 48px) !important;
  max-width: 680px !important;
  margin: 0 auto !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
}

@media (max-width: 767.98px) {
  #plugin-vditor-mde .vditor-wysiwyg pre.vditor-reset,
  #plugin-vditor-mde .vditor-ir pre.vditor-reset,
  #plugin-vditor-mde .vditor-ir .vditor-sv {
    width: calc(100% - 20px) !important;
  }
}

/* 非全屏时让外层留白与内层正文一样是白色，整块编辑区融为一体 */
#plugin-vditor-mde:not(.is-fullscreen) .vditor {
  /* 统一两个变量，避免编辑区获得焦点时从 panel 色切到 textarea 色出现色块 */
  --hs-vditor-nonfs-bg: var(--panel-background-color, #fff);
  --textarea-background-color: var(--hs-vditor-nonfs-bg);
}
#plugin-vditor-mde:not(.is-fullscreen) .vditor,
#plugin-vditor-mde:not(.is-fullscreen) .vditor-content,
#plugin-vditor-mde:not(.is-fullscreen) .vditor-wysiwyg,
#plugin-vditor-mde:not(.is-fullscreen) .vditor-ir {
  background-color: var(--hs-vditor-nonfs-bg);
}
#plugin-vditor-mde:not(.is-fullscreen) .vditor-wysiwyg pre.vditor-reset,
#plugin-vditor-mde:not(.is-fullscreen) .vditor-ir pre.vditor-reset,
#plugin-vditor-mde:not(.is-fullscreen) .vditor-wysiwyg pre.vditor-reset:focus,
#plugin-vditor-mde:not(.is-fullscreen) .vditor-ir pre.vditor-reset:focus {
  background-color: var(--hs-vditor-nonfs-bg);
}

/* 宽屏与前台正文排版一致：≥1250px 使用 18px 正文字号 */
@media (min-width: 1250px) {
  #plugin-vditor-mde .vditor-reset,
  #plugin-vditor-mde .vditor-ir .vditor-sv {
    font-size: 18px !important;
  }
}
</style>
