<!--
  ============================================================
   作者：沐夏
   日期：2026-10-22
   版权声明：本代码归沐夏所有。
     · 禁止滥用本人代码（含用于违法违规、恶意攻击、侵犯他人权益等用途）；
     · 禁止在未经本人授权的情况下直接搬运本代码（含复制、转载、用于商业项目）。
     此注释为版权与授权声明，禁止删除。
  ============================================================
-->
<!-- 沐夏制作：Muxoo-AgentHub Agent中控台入口 -->
<script setup lang="ts">
import zhCn from "element-plus/es/locale/lang/zh-cn";
import { ElConfigProvider } from "element-plus";
import { defineAsyncComponent, onMounted, onUnmounted, ref, watch, computed } from "vue";
import { usePreferredReducedMotion } from "@vueuse/core";
import { useAppStore } from "./stores/app";
import { useSyncStore } from "./stores/sync";
import { useUsageStore } from "./stores/usage";
import Sidebar from "./components/Sidebar.vue";
import AppTopBar from "./components/AppTopBar.vue";
import PageTabs from "./components/PageTabs.vue";
const SettingsDialog = defineAsyncComponent(() => import("./components/config/SettingsDialog.vue"));
const ConfigSkillsSection = defineAsyncComponent(() => import("./components/config/ConfigSkillsSection.vue"));
const ConfigUsageSection = defineAsyncComponent(() => import("./components/config/ConfigUsageSection.vue"));
const ConfigProxySection = defineAsyncComponent(() => import("./components/config/ConfigProxySection.vue"));
import SkillsHelpDialog from "./components/SkillsHelpDialog.vue";
// 各模块的页面视图：各自独立目录，分别开发互不干扰
const SkillsDashboardView = defineAsyncComponent(() => import("./views/skills/SkillsDashboardView.vue"));
const SkillsLibraryView = defineAsyncComponent(() => import("./views/skills/SkillsLibraryView.vue"));
const SkillsDedupView = defineAsyncComponent(() => import("./views/skills/SkillsDedupView.vue"));
const SkillsSyncView = defineAsyncComponent(() => import("./views/skills/SkillsSyncView.vue"));
const SkillsWebdavView = defineAsyncComponent(() => import("./views/skills/SkillsWebdavView.vue"));
const SkillsSkillDetailView = defineAsyncComponent(() => import("./views/skills/SkillsSkillDetailView.vue"));
// 用量统计模块（原「用量记录同步」）：数据源顶栏 + 五个页面 + 同步进度弹窗
import SyncTopBar from "./components/sync/SyncTopBar.vue";
import SyncDialog from "./components/sync/SyncDialog.vue";
const SyncOverviewView = defineAsyncComponent(() => import("./views/sync/OverviewView.vue"));
const SyncDetailView = defineAsyncComponent(() => import("./views/sync/DetailView.vue"));
const SyncCostsView = defineAsyncComponent(() => import("./views/sync/CostsView.vue"));
const SyncBillingRulesView = defineAsyncComponent(() => import("./views/sync/BillingRulesView.vue"));
const SyncLogView = defineAsyncComponent(() => import("./views/sync/LogView.vue"));
const ProxyHomeView = defineAsyncComponent(() => import("./views/proxy/ProxyHomeView.vue"));
const ProxyAgentsView = defineAsyncComponent(() => import("./views/proxy/ProxyAgentsView.vue"));
const ProxyExpiryView = defineAsyncComponent(() => import("./views/proxy/ProxyExpiryView.vue"));
// 签到中心：每日签到 / 新手福利 / 活动福利 / 成长任务四节（后端 adminPanels 决定显隐）
const ProxyCheckinView = defineAsyncComponent(() => import("./views/proxy/ProxyCheckinView.vue"));
const ProxyPoolSyncView = defineAsyncComponent(() => import("./views/proxy/ProxyPoolSyncView.vue"));
const ProxyLogView = defineAsyncComponent(() => import("./views/proxy/ProxyLogView.vue"));
// 记忆中枢模块：9 个页面 + 隐藏配置页（模块级 .memory-scope 样式作用域，可整体剥离）
// 「待确认」收件箱不再是独立页签，已并入记忆浏览的第三个视图（components/memory/MemReviewPanel）
const MemoryDashboardView = defineAsyncComponent(() => import("./views/memory/DashboardView.vue"));
const MemoryBrowseView = defineAsyncComponent(() => import("./views/memory/BrowseView.vue"));
const MemoryProjectsView = defineAsyncComponent(() => import("./views/memory/ProjectsView.vue"));
const MemoryProfileView = defineAsyncComponent(() => import("./views/memory/ProfileView.vue"));
const MemoryAgentsView = defineAsyncComponent(() => import("./views/memory/AgentsView.vue"));
const MemoryHubView = defineAsyncComponent(() => import("./views/memory/HubView.vue"));
const MemoryIndexView = defineAsyncComponent(() => import("./views/memory/IndexView.vue"));
const MemoryAutoView = defineAsyncComponent(() => import("./views/memory/AutoView.vue"));
const MemoryImportView = defineAsyncComponent(() => import("./views/memory/ImportView.vue"));
const MemorySyncView = defineAsyncComponent(() => import("./views/memory/SyncView.vue"));
const MemoryLogicView = defineAsyncComponent(() => import("./views/memory/LogicView.vue"));
import MemoryDetailDrawer from "./components/memory/MemoryDetailDrawer.vue";
const ConfigMemorySection = defineAsyncComponent(() => import("./components/config/ConfigMemorySection.vue"));
// 提示词库模块：优化 / 优化历史 / 个人库 / 同步 四页 + 隐藏的详情编辑器（页 id 见方案总纲：prompt-detail）。
// 「线上提示词库」是二期占位页（MODULES 里 disabled），刻意不挂任何组件——
// 挂一个空组件等于为一个还没实现的页面白付一次懒挂载开销
const PromptsOptimizeView = defineAsyncComponent(() => import("./views/prompts/OptimizeView.vue"));
const PromptsHistoryView = defineAsyncComponent(() => import("./views/prompts/HistoryView.vue"));
const PromptsLibraryView = defineAsyncComponent(() => import("./views/prompts/LibraryView.vue"));
const PromptsOnlineView = defineAsyncComponent(() => import("./views/prompts/OnlineView.vue"));
const PromptsSyncView = defineAsyncComponent(() => import("./views/prompts/SyncView.vue"));
const PromptsPromptDetailView = defineAsyncComponent(() => import("./views/prompts/PromptDetailView.vue"));
const ConfigPromptsSection = defineAsyncComponent(() => import("./components/config/ConfigPromptsSection.vue"));
// 本地网关模块：六个页面（总览 / 服务与密钥 / 路由与渠道 / 模型目录 / 请求日志 / 接入与文档）
// 账号体系复用号池，本模块不建第二套账号模型；后端未接入时各页显示「后端未就绪」占位
const LocalgwDashboardView = defineAsyncComponent(() => import("./views/localgw/LocalgwDashboardView.vue"));
const LocalgwKeysView = defineAsyncComponent(() => import("./views/localgw/LocalgwKeysView.vue"));
const LocalgwRoutingView = defineAsyncComponent(() => import("./views/localgw/LocalgwRoutingView.vue"));
const LocalgwModelsView = defineAsyncComponent(() => import("./views/localgw/LocalgwModelsView.vue"));
const LocalgwLogView = defineAsyncComponent(() => import("./views/localgw/LocalgwLogView.vue"));
const LocalgwAccessView = defineAsyncComponent(() => import("./views/localgw/LocalgwAccessView.vue"));
const LocalgwStatsView = defineAsyncComponent(() => import("./views/localgw/LocalgwStatsView.vue"));
const LocalgwProvidersView = defineAsyncComponent(() => import("./views/localgw/LocalgwProvidersView.vue"));
const LocalgwCcSwitchView = defineAsyncComponent(() => import("./views/localgw/LocalgwCcSwitchView.vue"));
const LocalgwNetProxyView = defineAsyncComponent(() => import("./views/localgw/LocalgwNetProxyView.vue"));
const ConfigLocalgwSection = defineAsyncComponent(() => import("./components/config/ConfigLocalgwSection.vue"));
// 容器（Docker 网关托管）专属板块：这三个视图只在 capabilities 下发对应 module key 时才会被
// seen()/on() 命中，桌面形态左栏根本没有入口 ⇒ 分支常驻模板里也不会被挂载、不会发请求
const ContainerOverviewView = defineAsyncComponent(() => import("./views/container/ContainerOverview.vue"));
const InsightsUsageView = defineAsyncComponent(() => import("./views/insights/InsightsUsageView.vue"));
const InsightsPricingView = defineAsyncComponent(() => import("./views/insights/InsightsPricingView.vue"));
const PluginsView = defineAsyncComponent(() => import("./views/plugins/PluginsView.vue"));
import { useMemoryStore } from "./stores/memory";
import * as api from "./api/ipc";
import { isWebTransport } from "./api/caps";
import type { AppConfig, UpdateEvent } from "./types";

const app = useAppStore();
// 窄屏抽屉开合（仅容器形态渲染钩子，见模板处说明）。切板块后自动收起：
// 手机上一边看抽屉一边点页面，抽屉会一直压着正文，收起才是用户预期的"选完就走"。
const webMode = isWebTransport();
const navOpen = ref(false);
watch(() => `${app.activeModule}/${app.activePage}`, () => { navOpen.value = false; });
const usage = useSyncStore();
const memory = useMemoryStore();

/** 记忆中枢默认页签：ui.defaultTab（只在首次进入该模块时生效，之后记住用户点过的页） */
let memoryDefaultApplied = false;
const usageData = useUsageStore();

/** 系统级减弱动效偏好（VueUse 托管媒体查询，动效层统一听它） */
const reducedMotion = usePreferredReducedMotion();

/** [a, b) 区间随机数 */
const rand = (a: number, b: number) => a + Math.random() * (b - a);

/** 背景液态色块的随机漂移参数：位置尺寸写死在 CSS 里，路径 / 周期 / 相位每次启动现摇一份
    （绑在元素 style 上，首帧就是随机值，不会先按默认值动一下再跳） */
const blobs = Array.from({ length: 5 }, () => {
  const offset = () => `${rand(-13, 13).toFixed(2)}%`;
  return {
    "--dur": `${rand(52, 96).toFixed(1)}s`,
    "--delay": `-${rand(0, 70).toFixed(1)}s`,
    "--fx": offset(),
    "--fy": offset(),
    "--gx": offset(),
    "--gy": offset(),
    "--tx": offset(),
    "--ty": offset(),
    "--fs": rand(0.86, 1).toFixed(3),
    "--gs": rand(1.02, 1.14).toFixed(3),
    "--ts": rand(1.14, 1.3).toFixed(3),
  };
});

/** 卡片聚光的委托目标（与各模块的 :hover 聚光 CSS 对应）：
    bindPointer 按它写 --mx/--my；关闭鼠标光影时按同一份清单复位残位 */
const SPOT_TARGETS = ".card, .kpi, .module-card, .mem-card, .mem-kpi, .mem-tile";

/** 鼠标交互 · 其一：玻璃壳内的反光。光标在窗口里的相对位置 = 全窗口唯一光源的位置，
   反光落在各壳的 ::before 上（z-index: -1，在壳面之内、内容之下），不会盖住任何东西
   其二：卡片悬停时的卡内聚光（--mx/--my 写进卡片自己的坐标）
   事件里只记坐标，DOM 写入合并到每帧一次：--sx/--sy 挂在 :root 上，一动就是全文档
   样式重算，高报点率鼠标下会以百Hz频率全量失效；反光自带 0.6s 过渡，低频更新目标值
   视觉无异（衔接交给过渡本身），阈值 0.35% ≈ 全程一百步。
   整组归「光池追随」开关（默认关）：关闭时不装监听、鼠标移动零写入，避免全文档重算 */
function bindPointer() {
  let mx = -1;
  let my = -1;
  let pmx = -1;
  let pmy = -1; // 上次写入卡片聚光的坐标：光标停住时不重复 gBCR / 写样式
  let wSx = NaN;
  let wSy = NaN; // 上次写入的反光位（NaN 比较恒 false，保证首帧必写）
  let hotEl: HTMLElement | null = null;
  let raf = 0;

  const tick = () => {
    raf = 0;
    // 先读后写：gBCR 读干净布局，所有样式写入都放在读取之后
    let wrote = false;
    if (hotEl && (mx !== pmx || my !== pmy)) {
      const r = hotEl.getBoundingClientRect();
      hotEl.style.setProperty("--mx", `${(mx - r.left).toFixed(1)}px`);
      hotEl.style.setProperty("--my", `${(my - r.top).toFixed(1)}px`);
      pmx = mx;
      pmy = my;
      wrote = true;
    }
    const sx = ((mx / window.innerWidth) * 2 - 1) * 18;
    const sy = ((my / window.innerHeight) * 2 - 1) * 18;
    if (!(Math.abs(sx - wSx) < 0.35 && Math.abs(sy - wSy) < 0.35)) {
      wSx = sx;
      wSy = sy;
      document.documentElement.style.setProperty("--sx", `${sx.toFixed(2)}%`);
      document.documentElement.style.setProperty("--sy", `${sy.toFixed(2)}%`);
      wrote = true;
    }
    // 光标停住且变化低于阈值：挂起，下一次 mousemove 再唤醒
    if (wrote) raf = requestAnimationFrame(tick);
  };

  const onMove = (e: MouseEvent) => {
    mx = e.clientX;
    my = e.clientY;
    // 记忆中枢的玻璃卡片（mem-card/mem-kpi/mem-tile）与用量统计卡片共用同一套聚光委托
    hotEl = (e.target as HTMLElement)?.closest?.(SPOT_TARGETS) as HTMLElement | null;
    if (!raf) raf = requestAnimationFrame(tick);
  };

  window.addEventListener("mousemove", onMove, { passive: true });
  return () => {
    window.removeEventListener("mousemove", onMove);
    if (raf) cancelAnimationFrame(raf);
  };
}

/** 鼠标交互 · 其三（底板主体）：整片液态背景随光标轻微偏移，两团光池在玻璃之下慢慢追过去。
   两层速度不同，拉开纵深；滚动时背景再反向错一层（软钳制 ±38px），形成背景视差。
   都在 z-index: -1 的底板里，隔着玻璃壳被折射出来。
   「光池追随」开关覆盖全部"光标驱动"的部分（背景偏移 + 两团光斑）：
   关闭时不装 mousemove 监听、也不接管光斑（留在初始屏外 + html.fx-pools-off 隐藏）；
   滚动视差属背景层本身，仍随总开关走 */
function bindBackdrop() {
  const ambient = document.querySelector<HTMLElement>(".ambient");
  const follow = app.config.fxPools; // 光标视差与光池都归「光池追随」
  const pools = follow ? Array.from(document.querySelectorAll<HTMLElement>(".pool")) : [];
  if (!ambient && !pools.length) return () => {};
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return () => {};

  const speed = [0.05, 0.1]; // 一慢一快：慢的像底层液体，快的像浮在上面的一层
  let tx = window.innerWidth / 2;
  let ty = window.innerHeight / 2;
  let ax = 0;
  let ay = 0;
  // 页面滚动驱动的背景视差：tanh 软钳制，滚得再深背景也只偏移一小段
  let scrollRaw = 0;
  let scrollSmooth = 0;
  const pos = pools.map(() => ({ x: tx, y: ty }));

  const onMove = (e: MouseEvent) => {
    tx = e.clientX;
    ty = e.clientY;
    wake();
  };
  if (follow) window.addEventListener("mousemove", onMove, { passive: true });
  // capture：.page / .sync-page 这些内部滚动容器的 scroll 不冒泡，必须在捕获阶段拿
  const onScroll = (e: Event) => {
    const scroller = e.target as HTMLElement;
    if (scroller?.classList?.contains("page") || scroller?.classList?.contains("sync-page")) {
      scrollRaw = scroller.scrollTop;
      wake();
    }
  };
  window.addEventListener("scroll", onScroll, { capture: true, passive: true });

  let raf = 0;
  const wake = () => {
    if (!raf) raf = requestAnimationFrame(tick);
  };
  const tick = () => {
    raf = requestAnimationFrame(tick);
    // 整片背景朝光标侧偏移（上限 ±14px），像液面被轻轻推了一下（关闭光池跟随时恒为 0）
    const axT = follow ? ((tx / window.innerWidth) * 2 - 1) * 14 : 0;
    const ayT = follow ? ((ty / window.innerHeight) * 2 - 1) * 14 : 0;
    ax += (axT - ax) * 0.05;
    ay += (ayT - ay) * 0.05;
    // 滚动视差：内容往上走，背景以约 6% 的速率反向错开，缓动追随不生硬
    scrollSmooth += (scrollRaw - scrollSmooth) * 0.08;
    const par = -38 * Math.tanh(scrollSmooth / 700);
    if (ambient) ambient.style.transform = `translate3d(${ax.toFixed(2)}px, ${(ay + par).toFixed(2)}px, 0)`;
    pools.forEach((el, i) => {
      const p = pos[i];
      const sp = speed[i] ?? 0.08;
      p.x += (tx - p.x) * sp;
      p.y += (ty - p.y) * sp;
      el.style.transform = `translate3d(${p.x.toFixed(1)}px, ${(p.y + par * (i ? 0.5 : 0.8)).toFixed(1)}px, 0)`;
    });
    // 全部追随量收敛（光标停住、滚动停住、光池追上光标）后挂起：背景静止，
    // 玻璃壳的 backdrop-filter 不再被逼着逐帧重采样；下次鼠标/滚动事件唤醒。
    // 收敛耗时即"光池慢慢追过去"的设计时长，追完即停
    const settled =
      Math.abs(axT - ax) < 0.05 &&
      Math.abs(ayT - ay) < 0.05 &&
      Math.abs(scrollRaw - scrollSmooth) < 0.05 &&
      pos.every((p) => Math.abs(tx - p.x) < 0.05 && Math.abs(ty - p.y) < 0.05);
    if (settled) {
      cancelAnimationFrame(raf);
      raf = 0;
    }
  };
  raf = requestAnimationFrame(tick);

  return () => {
    cancelAnimationFrame(raf);
    window.removeEventListener("mousemove", onMove);
    window.removeEventListener("scroll", onScroll, { capture: true });
  };
}

/** 粒子场：极淡的慢速尘粒铺在最底层（z-index: -2，在液态色块之下被玻璃一起折射），
   随页面滚动有 2% 速率的视差，纯粹的氛围层，不抢任何主体信息。
   受「粒子尘场」子开关控制（默认关）：开启会持续重绘并驱动毛玻璃重新采样 */
function bindParticles() {
  const canvas = document.querySelector<HTMLCanvasElement>(".particles");
  if (!canvas) return () => {};
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return () => {};
  const ctx = canvas.getContext("2d");
  if (!ctx) return () => {};

  let w = 0;
  let h = 0;
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  function resize() {
    w = window.innerWidth;
    h = window.innerHeight;
    canvas!.width = w * dpr;
    canvas!.height = h * dpr;
    ctx!.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  resize();
  window.addEventListener("resize", resize);

  // 两种色相：主绿与信息蓝，与液态色块同一套色温。
  // 细分两档：多数是背景浮尘，少数是更慢更淡的大颗粒，两层速度差拉出景深
  const COLORS = ["68, 224, 127", "92, 157, 255"];
  const dots = Array.from({ length: 58 }, (_, i) => {
    const big = i % 9 === 0; // 约 6 颗大颗粒
    return {
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight,
      vx: rand(-4, 4) * (big ? 0.5 : 1), // px/s
      vy: rand(-6, -1.5) * (big ? 0.45 : 1), // 整体缓慢上浮
      r: big ? rand(2.2, 3.4) : rand(0.6, 1.5),
      c: COLORS[Math.random() < 0.72 ? 0 : 1],
      a: big ? rand(0.05, 0.13) : rand(0.1, 0.3),
      ph: rand(0, Math.PI * 2), // 闪烁相位
      ps: rand(0.4, 1.1), // 闪烁速率
      par: big ? 0.045 : 0.02, // 各自的视差速率：大颗粒更近，滚得更多
    };
  });

  let scrollRaw = 0;
  let scrollSmooth = 0;
  const onScroll = (e: Event) => {
    const scroller = e.target as HTMLElement;
    if (scroller?.classList?.contains("page") || scroller?.classList?.contains("sync-page")) {
      scrollRaw = scroller.scrollTop;
    }
  };
  window.addEventListener("scroll", onScroll, { capture: true, passive: true });

  let raf = 0;
  let prev = performance.now();
  let lastDraw = 0;
  const tick = (now: number) => {
    raf = requestAnimationFrame(tick);
    // 绘制限频 ~30fps：粒子是缓慢上浮的尘粒，绘制间隔拉倍肉眼无差，
    // 背景层的变化频率却减半，玻璃 backdrop 采样随之减负
    if (now - lastDraw < 30) return;
    const dt = Math.min((now - prev) / 1000, 0.05);
    prev = now;
    lastDraw = now;
    scrollSmooth += (scrollRaw - scrollSmooth) * 0.06;
    ctx!.clearRect(0, 0, w, h);
    for (const d of dots) {
      d.x += d.vx * dt;
      d.y += d.vy * dt;
      // 出界回绕：上方飘出从底部回来，左右同理
      if (d.y < -8) d.y = h + 8;
      if (d.y > h + 8) d.y = -8;
      if (d.x < -8) d.x = w + 8;
      if (d.x > w + 8) d.x = -8;
      const tw = 0.65 + 0.35 * Math.sin(now / 1000 * d.ps + d.ph);
      let dy = (d.y + scrollSmooth * d.par) % (h + 16);
      if (dy < -8) dy += h + 16;
      ctx!.beginPath();
      ctx!.arc(d.x, dy - 8, d.r, 0, Math.PI * 2);
      ctx!.fillStyle = `rgba(${d.c}, ${(d.a * tw).toFixed(3)})`;
      ctx!.fill();
    }
  };
  // 最小化到托盘 / 遮挡时停绘，恢复时重置计时防 dt 巨跳
  const onVisibility = () => {
    if (document.hidden) {
      cancelAnimationFrame(raf);
      raf = 0;
    } else {
      prev = performance.now();
      lastDraw = 0;
      if (!raf) raf = requestAnimationFrame(tick);
    }
  };
  document.addEventListener("visibilitychange", onVisibility);
  raf = requestAnimationFrame(tick);

  return () => {
    cancelAnimationFrame(raf);
    document.removeEventListener("visibilitychange", onVisibility);
    window.removeEventListener("resize", resize);
    window.removeEventListener("scroll", onScroll, { capture: true });
  };
}

/** 按钮点击涟漪：一次向外扩散，动画跑完自清（原生 .btn 与 Element 的 .el-button 都吃） */
function bindRipple() {
  const onDown = (e: PointerEvent) => {
    const btn = (e.target as HTMLElement)?.closest?.("button.btn, button.el-button") as HTMLButtonElement | null;
    if (!btn || btn.disabled) return;
    // 文字按钮不铺涟漪
    if (btn.classList.contains("btn-link") || btn.classList.contains("is-link") || btn.classList.contains("is-text")) return;
    const r = btn.getBoundingClientRect();
    const d = Math.max(r.width, r.height) * 2.4;
    const dot = document.createElement("span");
    dot.className = "ripple";
    dot.style.width = dot.style.height = `${d}px`;
    dot.style.left = `${e.clientX - r.left - d / 2}px`;
    dot.style.top = `${e.clientY - r.top - d / 2}px`;
    dot.addEventListener("animationend", () => dot.remove());
    btn.appendChild(dot);
  };
  document.addEventListener("pointerdown", onDown);
  return () => document.removeEventListener("pointerdown", onDown);
}

let dispose: (() => void)[] = [];

/** 装饰动效绑定集（仅展示层：涟漪/渐入/数字补间）。
    「界面动效」总开关切换时整体拆装；数据加载、轮询、同步等业务逻辑不在此列，
    不受开关影响 */
let fxBinds: (() => void)[] = [];
/** 光影层绑定（鼠标互动光影 + 液态背景 + 粒子尘场）：分别受「光池追随 / 粒子尘场」开关控制。
    与 fxBinds 分开拆装：切换子开关不重装渐入等绑定，已播过动画的页面内容不会重播 */
let fxLayerBinds: (() => void)[] = [];
function mountFxLayers() {
  fxLayerBinds = [bindBackdrop()];
  if (app.config.fxPools) fxLayerBinds.push(bindPointer());
  if (app.config.fxParticles) fxLayerBinds.push(bindParticles());
}
/** 只拆绑定、不动背景位姿：重装后从当前位置继续缓动，子开关来回切不会让背景跳回原点；
    但鼠标写入的残位必须复位——反光回 CSS 默认位、聚光回卡心（否则悬停时亮斑停在上次位置） */
function unmountFxLayers() {
  fxLayerBinds.forEach((fn) => fn());
  fxLayerBinds = [];
  const rootStyle = document.documentElement.style;
  rootStyle.removeProperty("--sx");
  rootStyle.removeProperty("--sy");
  document.querySelectorAll<HTMLElement>(SPOT_TARGETS).forEach((el) => {
    el.style.removeProperty("--mx");
    el.style.removeProperty("--my");
  });
}
function mountFx() {
  // 数字滚动补间（bindCountUp）会逐帧改写整屏 KPI 文本并反复触发样式/布局，
  // 切页后出现肉眼可见的"加载感"；为保秒切，仅保留点击涟漪。
  fxBinds = [bindRipple()];
  mountFxLayers();
}
/** 拆除动效绑定并复位 JS 写入的残留样式（背景偏移归零等），配合 html.fx-off 回到纯静态 */
function unmountFx() {
  fxBinds.forEach((fn) => fn());
  fxBinds = [];
  unmountFxLayers();
  const ambient = document.querySelector<HTMLElement>(".ambient");
  if (ambient) ambient.style.transform = "";
  document.querySelectorAll<HTMLElement>(".pool").forEach((el) => (el.style.transform = ""));
}

onMounted(() => {
  app.load();
  usage.load(); // 用量同步：配置/数据源清单/同步进度轮询（与原应用一致）
  usageData.startDayWatcher(); // 跨天换日守护：过 0 点自动把「今日/本月」口径的数据换到新一天
  app.refreshUpdateStatus(); // 启动拉一次更新状态，维护设置齿轮红点
  app.refreshPlugins(); // 外置插件清单：侧栏入口据此显隐（无插件时为空数组）
  // 更新事件全局唯一监听：focus-update 打开设置弹窗 · 检查更新并自增信号（滚动高亮由
  // ConfigUpdateSection 据 configFocusUpdate 执行）；state 回流顺带维护红点（浏览器预览无桥接返回 undefined）
  const offFocusUpdate = api.onUpdateEvent((e) => {
    const ev = e as UpdateEvent;
    if (ev.event === "focus-update") {
      app.openSettings("update");
      app.configFocusUpdate++;
      return;
    }
    if (ev.event === "usage-local-synced" || ev.event === "usage-synced") {
      // 后台半小时本地统计 / 定时 WebDAV 同步跑完：静默重拉总览数据（在途请求/失败都已在 store 内兜底）。
      // 远程同步也要刷新：它可能拉进其他设备的新记录，不刷的话界面上看不出定时同步跑过
      usageData.refreshQuietly();
      return;
    }
    // 记忆中枢事件分流：store.onEvent 维护新记忆高亮/索引进度/统计重拉
    if ((ev as { event?: string }).event === "memory") {
      memory.onEvent(ev as unknown as Parameters<typeof memory.onEvent>[0]);
      return;
    }
    // main 侧托盘等直写配置后的广播：重拉内存快照，防设置页旧快照把新值冲掉
    if ((ev as { event?: string }).event === "config-changed") {
      app.refreshConfig();
      return;
    }
    // 桌宠右键菜单 / 缩放改配置后的广播：直接替换内存里的 pet 段。
    // 不处理的话，之后任何一次「保存设置」（提交整份 config）都会用启动时的旧 pet 把改动冲掉。
    if ((ev as { event?: string }).event === "pet-config-changed") {
      const petCfg = (ev as { config?: AppConfig["pet"] }).config;
      if (petCfg) app.config.pet = petCfg;
      return;
    }
    app.updateAvailable = ev.status === "available" || ev.status === "downloaded";
  });
  // 动效装配：此刻 config 仍是初始默认值（load 异步未回），先按 localStorage 镜像判定
  //（与 main.ts 首帧同一口径，关闭动效的用户不会先闪一段 JS 渐入）；load() 完成后的 watch 再按配置纠偏
  if (localStorage.getItem("agenthub.fx") !== "0") mountFx();
  if (offFocusUpdate) dispose.push(offFocusUpdate);
});
onUnmounted(() => {
  unmountFx();
  dispose.forEach((fn) => fn());
});

/** 「界面动效」总开关（设置 · 通用）：CSS 侧由 store.applyFx 切的 html.fx-off 即时压停，
    JS 侧这里整体拆装装饰绑定 */
watch(
  () => app.config.fx,
  (on) => {
    unmountFx();
    if (on) mountFx();
  }
);

/** 「粒子尘场 / 光池追随」两个子开关互相独立：只重装光影层绑定（页面内容不重播渐入）。
    总开关关闭时这层本就没装，等总开关重新打开时再按各自的值装配 */
watch([() => app.config.fxParticles, () => app.config.fxPools], () => {
  if (!app.config.fx) return;
  unmountFxLayers();
  mountFxLayers();
});

/** 记忆中枢默认页签：ui.defaultTab（首次进入该模块时落到配置页签，之后记住用户点过的页） */
watch(
  () => app.activeModule,
  (m) => {
    if (m !== "memory" || memoryDefaultApplied) return;
    memoryDefaultApplied = true;
    void memory.loadAll().then(() => {
      const def = memory.cfg("ui.defaultTab", "dashboard");
      if (typeof def === "string" && app.pagesOf.some((p) => p.id === def)) app.activePage = def;
    });
  }
);

/** 当前是否停在某模块某页（v-show 与进场动画条件共用） */
const on = (mod: string, page: string) => app.activeModule === mod && app.activePage === page;

/** 懒挂载：页面首次进入才挂载（数据加载走各自的 onMounted），之后 v-show 保活不切状态。
    避免启动时就把十几个页面的扫描/探测 IPC 全打一遍。
    首键要等 load() 定下启动板块（自定义排序第一个）再记：loaded 翻真前的初始默认值
    不能抢先挂载，否则启动板块在别的模块时技能仓库仪表盘会被白白拉起一遍 */
const visited = ref<Record<string, boolean>>({});
watch(
  [() => app.loaded, () => `${app.activeModule}/${app.activePage}`],
  ([loaded, k]) => {
    if (loaded) {
      visited.value[k] = true;
      // 同一处顺带镜像「上次停留的页面」：轻量模式销毁界面后唤回时据此回到原处
      // （loaded 翻真前的默认值不记，否则会把恢复出来的真实位置冲掉）
      app.mirrorActivePage();
    }
  },
  { immediate: true }
);

// 后台预热页面 chunk（只 import 不挂载）：当前模块所有页 + 各模块首页。
// 目的是首次点页签/首次切模块不出现异步加载空白；内存只增加模块代码，不增加隐藏页面 DOM。
const prefetchedKeys = new Set<string>();
function prefetchKey(key: string) {
  if (prefetchedKeys.has(key)) return;
  const fn = PAGE_LOADERS[key];
  if (!fn) return;
  prefetchedKeys.add(key);
  fn().catch(() => prefetchedKeys.delete(key));
}
function prefetchModulePages(mod: string) {
  for (const key of Object.keys(PAGE_LOADERS)) {
    if (key.startsWith(`${mod}/`)) prefetchKey(key);
  }
}
function prefetchFirstPages() {
  for (const mod of app.orderedModules) {
    const first = app.moduleOf(mod.key)?.pages?.[0];
    if (first) prefetchKey(`${mod.key}/${first.id}`);
  }
}
watch(
  () => app.loaded,
  (ok) => {
    if (!ok) return;
    // 启动首屏稳定后再预取，不和首帧抢资源
    setTimeout(prefetchFirstPages, 350);
    setTimeout(() => prefetchModulePages(app.activeModule), 180);
  },
  { immediate: true }
);
watch(
  () => app.activeModule,
  (m) => {
    if (app.loaded) setTimeout(() => prefetchModulePages(m), 60);
  }
);
const seen = (mod: string, page: string) => !!visited.value[`${mod}/${page}`];

/** 热页 LRU（最多保留 WARM_PAGE_LIMIT 个页面保持排版叠放）：最近访问的页面切换只翻转 opacity/pointer-events；
 *  更早页面落回 display:none，避免把所有访问过的页面都留在布局/绘制缓存里把内存抬高 */
const WARM_PAGE_LIMIT = 8;
const warmMap = ref<Record<string, boolean>>({});
const warmOrder: string[] = [];
const pageKey = (mod: string, page: string) => `${mod}/${page}`;
function warmOn(mod: string, page: string) {
  return on(mod, page) || !!warmMap.value[pageKey(mod, page)];
}
watch(
  () => pageKey(app.activeModule, app.activePage),
  (k) => {
    const idx = warmOrder.indexOf(k);
    if (idx >= 0) warmOrder.splice(idx, 1);
    warmOrder.unshift(k);
    warmMap.value[k] = true;
    while (warmOrder.length > WARM_PAGE_LIMIT) {
      const gone = warmOrder.pop()!;
      delete warmMap.value[gone];
    }
  },
  { immediate: true }
);

/** 当前 (模块, 页) 是否是 MODULES 里声明过的合法组合（config 是各模块隐藏的配置页，不在 MODULES 中）。
 *  正常路径恒真 —— 左侧栏只发 MODULES 里的页 id，恢复上次位置时也校验过；
 *  只有配置被手改坏（activePage 残留已删除的旧 id、pageBeforeConfig 指向已下线页）时才为假。
 *  模板据此给「没有任何视图承接的页」一块可见提示，而不是留一片空白主区。
 *  为什么用 MODULES 反查而不是维护一份「有视图的页清单」：后者是模板分支的复制品，
 *  新增页面时漏同步就会把正常页误判成不存在（宁可漏报，不可误报）。 */

// 页面 chunk 预热表：仅加载 JS/CSS，不挂载组件（挂载仍按 visited 懒进行）
const PAGE_LOADERS: Record<string, () => Promise<unknown>> = {
  "skills/dashboard": () => import("./views/skills/SkillsDashboardView.vue"),
  "skills/library": () => import("./views/skills/SkillsLibraryView.vue"),
  "skills/dedup": () => import("./views/skills/SkillsDedupView.vue"),
  "skills/sync": () => import("./views/skills/SkillsSyncView.vue"),
  "skills/webdav": () => import("./views/skills/SkillsWebdavView.vue"),
  "skills/skill-detail": () => import("./views/skills/SkillsSkillDetailView.vue"),
  "sync/overview": () => import("./views/sync/OverviewView.vue"),
  "sync/detail": () => import("./views/sync/DetailView.vue"),
  "sync/costs": () => import("./views/sync/CostsView.vue"),
  "sync/billing": () => import("./views/sync/BillingRulesView.vue"),
  "sync/log": () => import("./views/sync/LogView.vue"),
  "proxy/home": () => import("./views/proxy/ProxyHomeView.vue"),
  "proxy/agents": () => import("./views/proxy/ProxyAgentsView.vue"),
  "proxy/checkin": () => import("./views/proxy/ProxyCheckinView.vue"),
  "proxy/expiry": () => import("./views/proxy/ProxyExpiryView.vue"),
  "proxy/poolsync": () => import("./views/proxy/ProxyPoolSyncView.vue"),
  "proxy/proxylog": () => import("./views/proxy/ProxyLogView.vue"),
  "memory/dashboard": () => import("./views/memory/DashboardView.vue"),
  "memory/browse": () => import("./views/memory/BrowseView.vue"),
  "memory/projects": () => import("./views/memory/ProjectsView.vue"),
  "memory/profile": () => import("./views/memory/ProfileView.vue"),
  "memory/hub": () => import("./views/memory/HubView.vue"),
  "memory/agents": () => import("./views/memory/AgentsView.vue"),
  "memory/index": () => import("./views/memory/IndexView.vue"),
  "memory/auto": () => import("./views/memory/AutoView.vue"),
  "memory/import": () => import("./views/memory/ImportView.vue"),
  "memory/sync": () => import("./views/memory/SyncView.vue"),
  "memory/logic": () => import("./views/memory/LogicView.vue"),
  "prompts/optimize": () => import("./views/prompts/OptimizeView.vue"),
  "prompts/history": () => import("./views/prompts/HistoryView.vue"),
  "prompts/library": () => import("./views/prompts/LibraryView.vue"),
  "prompts/online": () => import("./views/prompts/OnlineView.vue"),
  "prompts/sync": () => import("./views/prompts/SyncView.vue"),
  "prompts/prompt-detail": () => import("./views/prompts/PromptDetailView.vue"),
  "localgw/dashboard": () => import("./views/localgw/LocalgwDashboardView.vue"),
  "localgw/keys": () => import("./views/localgw/LocalgwKeysView.vue"),
  "localgw/models": () => import("./views/localgw/LocalgwModelsView.vue"),
  "localgw/stats": () => import("./views/localgw/LocalgwStatsView.vue"),
  "localgw/routing": () => import("./views/localgw/LocalgwRoutingView.vue"),
  "localgw/providers": () => import("./views/localgw/LocalgwProvidersView.vue"),
  "localgw/ccswitch": () => import("./views/localgw/LocalgwCcSwitchView.vue"),
  "localgw/netproxy": () => import("./views/localgw/LocalgwNetProxyView.vue"),
  "localgw/log": () => import("./views/localgw/LocalgwLogView.vue"),
  "localgw/access": () => import("./views/localgw/LocalgwAccessView.vue"),
  "container/overview": () => import("./views/container/ContainerOverview.vue"),
  "insights/usage": () => import("./views/insights/InsightsUsageView.vue"),
  "insights/pricing": () => import("./views/insights/InsightsPricingView.vue"),
  "plugins/list": () => import("./views/plugins/PluginsView.vue"),
};

const pageValid = computed(
  () => app.activePage === "config" || app.moduleOf(app.activeModule).pages.some((p) => p.id === app.activePage)
);
</script>

<template>
  <el-config-provider :locale="zhCn">
  <!-- 全库唯一的 locale 注入点：按需注册后没有 app.use(ElementPlus, { locale }) 了，
       el-date-picker 面板的月份/星期等内置文案全靠这里，删掉会静默回退英文。
       provider 自身不渲染 DOM 节点（config-provider 直接 renderSlot default），
       包一层不改变结构与 .app 的背景层叠。 -->
  <!-- 最底层：粒子尘场（z-index: -2）→ 随机涌动的液态色块 + 两团跟着光标游走的光池（z-index: -1），
       都在玻璃壳之下被折射出来；3D 球体作为氛围浮在主区右上的玻璃之下；
       最上面一层是颗粒质感。都不吃鼠标事件 -->
  <canvas class="particles" aria-hidden="true"></canvas>
  <div class="ambient" aria-hidden="true">
    <i v-for="(blob, i) in blobs" :key="i" :style="blob"></i>
  </div>
  <div class="pool" aria-hidden="true"></div>
  <div class="pool" aria-hidden="true"></div>
  <div class="orb" aria-hidden="true"><i></i></div>
  <div class="grain" aria-hidden="true"></div>
  <div class="app" :class="{ 'sidebar-open': navOpen }">
    <!-- 窄屏抽屉的两个钩子只在容器（Web 托管）形态渲染：
         · .nav-burger 在 ≤900px 才是可见按钮（global.css 断点外对它一个字都不写，
           所以桌面上必须靠 v-if 不渲染，否则会冒出一个没样式的裸按钮）；
         · .nav-scrim 是抽屉的遮罩，点它收起。
         桌面 caps 为 null ⇒ webMode=false ⇒ 这两个节点根本不存在，DOM 与今天一致。 -->
    <button
      v-if="webMode"
      class="nav-burger"
      type="button"
      :aria-expanded="navOpen ? 'true' : 'false'"
      aria-label="切换板块列表"
      @click="navOpen = !navOpen"
    ></button>
    <div v-if="webMode" class="nav-scrim" :class="{ 'sidebar-open': navOpen }" @click="navOpen = false"></div>
    <AppTopBar />
    <Sidebar />
    <PageTabs />
    <main class="main glass">
      <!-- 用量统计模块的数据源顶栏（原应用 AppBar）：仅「用量统计 · 总览」页显示；样式作用域在组件根上 -->
      <SyncTopBar v-if="seen('sync', 'overview')" v-show="on('sync', 'overview')" />
      <div class="pages" v-show="!app.pluginView">
        <SkillsDashboardView v-if="seen('skills', 'dashboard')" :class="{ 'pg-off': !on('skills', 'dashboard') && warmOn('skills', 'dashboard'), 'pg-cold': !warmOn('skills', 'dashboard') }" :inert="on('skills', 'dashboard') ? undefined : true" />
        <SkillsLibraryView v-if="seen('skills', 'library')" :class="{ 'pg-off': !on('skills', 'library') && warmOn('skills', 'library'), 'pg-cold': !warmOn('skills', 'library') }" :inert="on('skills', 'library') ? undefined : true" />
        <SkillsDedupView v-if="seen('skills', 'dedup')" :class="{ 'pg-off': !on('skills', 'dedup') && warmOn('skills', 'dedup'), 'pg-cold': !warmOn('skills', 'dedup') }" :inert="on('skills', 'dedup') ? undefined : true" />
        <SkillsSyncView v-if="seen('skills', 'sync')" :class="{ 'pg-off': !on('skills', 'sync') && warmOn('skills', 'sync'), 'pg-cold': !warmOn('skills', 'sync') }" :inert="on('skills', 'sync') ? undefined : true" />
        <SkillsWebdavView v-if="seen('skills', 'webdav')" :class="{ 'pg-off': !on('skills', 'webdav') && warmOn('skills', 'webdav'), 'pg-cold': !warmOn('skills', 'webdav') }" :inert="on('skills', 'webdav') ? undefined : true" />
        <SkillsSkillDetailView v-if="seen('skills', 'skill-detail')" :class="{ 'pg-off': !on('skills', 'skill-detail') && warmOn('skills', 'skill-detail'), 'pg-cold': !warmOn('skills', 'skill-detail') }" :inert="on('skills', 'skill-detail') ? undefined : true" />
        <!-- 用量统计五页：.sync-page 的样式作用域要求自身同时带 .sync-scope（见 styles/sync.css） -->
        <SyncOverviewView v-if="seen('sync', 'overview')" :class="{ 'pg-off': !on('sync', 'overview') && warmOn('sync', 'overview'), 'pg-cold': !warmOn('sync', 'overview') }" :inert="on('sync', 'overview') ? undefined : true" class="sync-scope" />
        <SyncDetailView v-if="seen('sync', 'detail')" :class="{ 'pg-off': !on('sync', 'detail') && warmOn('sync', 'detail'), 'pg-cold': !warmOn('sync', 'detail') }" :inert="on('sync', 'detail') ? undefined : true" class="sync-scope" />
        <SyncCostsView v-if="seen('sync', 'costs')" :class="{ 'pg-off': !on('sync', 'costs') && warmOn('sync', 'costs'), 'pg-cold': !warmOn('sync', 'costs') }" :inert="on('sync', 'costs') ? undefined : true" class="sync-scope" />
        <SyncBillingRulesView v-if="seen('sync', 'billing')" :class="{ 'pg-off': !on('sync', 'billing') && warmOn('sync', 'billing'), 'pg-cold': !warmOn('sync', 'billing') }" :inert="on('sync', 'billing') ? undefined : true" class="sync-scope" />
        <SyncLogView v-if="seen('sync', 'log')" :class="{ 'pg-off': !on('sync', 'log') && warmOn('sync', 'log'), 'pg-cold': !warmOn('sync', 'log') }" :inert="on('sync', 'log') ? undefined : true" class="sync-scope" />
        <ProxyHomeView v-if="seen('proxy', 'home')" :class="{ 'pg-off': !on('proxy', 'home') && warmOn('proxy', 'home'), 'pg-cold': !warmOn('proxy', 'home') }" :inert="on('proxy', 'home') ? undefined : true" />
        <ProxyAgentsView v-if="seen('proxy', 'agents')" :class="{ 'pg-off': !on('proxy', 'agents') && warmOn('proxy', 'agents'), 'pg-cold': !warmOn('proxy', 'agents') }" :inert="on('proxy', 'agents') ? undefined : true" />
        <ProxyCheckinView v-if="seen('proxy', 'checkin')" :class="{ 'pg-off': !on('proxy', 'checkin') && warmOn('proxy', 'checkin'), 'pg-cold': !warmOn('proxy', 'checkin') }" :inert="on('proxy', 'checkin') ? undefined : true" />
        <ProxyExpiryView v-if="seen('proxy', 'expiry')" :class="{ 'pg-off': !on('proxy', 'expiry') && warmOn('proxy', 'expiry'), 'pg-cold': !warmOn('proxy', 'expiry') }" :inert="on('proxy', 'expiry') ? undefined : true" />
        <ProxyPoolSyncView v-if="seen('proxy', 'poolsync')" :class="{ 'pg-off': !on('proxy', 'poolsync') && warmOn('proxy', 'poolsync'), 'pg-cold': !warmOn('proxy', 'poolsync') }" :inert="on('proxy', 'poolsync') ? undefined : true" />
        <ProxyLogView v-if="seen('proxy', 'proxylog')" :class="{ 'pg-off': !on('proxy', 'proxylog') && warmOn('proxy', 'proxylog'), 'pg-cold': !warmOn('proxy', 'proxylog') }" :inert="on('proxy', 'proxylog') ? undefined : true" />
        <!-- 记忆中枢九页：各页自带 .memory-scope 容器（样式作用域见 styles/memory.css）；
             模型与网关已上移到「设置」弹窗（平台级配置），调用统计并入仪表盘；待确认并入记忆浏览 -->
        <MemoryDashboardView v-if="seen('memory', 'dashboard')" :class="{ 'pg-off': !on('memory', 'dashboard') && warmOn('memory', 'dashboard'), 'pg-cold': !warmOn('memory', 'dashboard') }" :inert="on('memory', 'dashboard') ? undefined : true" class="page" />
        <MemoryBrowseView v-if="seen('memory', 'browse')" :class="{ 'pg-off': !on('memory', 'browse') && warmOn('memory', 'browse'), 'pg-cold': !warmOn('memory', 'browse') }" :inert="on('memory', 'browse') ? undefined : true" class="page" />
        <MemoryProjectsView v-if="seen('memory', 'projects')" :class="{ 'pg-off': !on('memory', 'projects') && warmOn('memory', 'projects'), 'pg-cold': !warmOn('memory', 'projects') }" :inert="on('memory', 'projects') ? undefined : true" class="page" />
        <MemoryProfileView v-if="seen('memory', 'profile')" :class="{ 'pg-off': !on('memory', 'profile') && warmOn('memory', 'profile'), 'pg-cold': !warmOn('memory', 'profile') }" :inert="on('memory', 'profile') ? undefined : true" class="page" />
        <!-- 接入与迁移：Agent 接入 + 导入历史 + 多机同步三段合一（v1.90 起为默认页签） -->
        <MemoryHubView v-if="seen('memory', 'hub')" :class="{ 'pg-off': !on('memory', 'hub') && warmOn('memory', 'hub'), 'pg-cold': !warmOn('memory', 'hub') }" :inert="on('memory', 'hub') ? undefined : true" class="page" />
        <!-- 旧三段页签保留渲染：老配置显式勾选过它们的用户仍能打开（默认白名单已切到 hub） -->
        <MemoryAgentsView v-if="seen('memory', 'agents')" :class="{ 'pg-off': !on('memory', 'agents') && warmOn('memory', 'agents'), 'pg-cold': !warmOn('memory', 'agents') }" :inert="on('memory', 'agents') ? undefined : true" class="page" />
        <MemoryIndexView v-if="seen('memory', 'index')" :class="{ 'pg-off': !on('memory', 'index') && warmOn('memory', 'index'), 'pg-cold': !warmOn('memory', 'index') }" :inert="on('memory', 'index') ? undefined : true" class="page" />
        <MemoryAutoView v-if="seen('memory', 'auto')" :class="{ 'pg-off': !on('memory', 'auto') && warmOn('memory', 'auto'), 'pg-cold': !warmOn('memory', 'auto') }" :inert="on('memory', 'auto') ? undefined : true" class="page" />
        <MemoryImportView v-if="seen('memory', 'import')" :class="{ 'pg-off': !on('memory', 'import') && warmOn('memory', 'import'), 'pg-cold': !warmOn('memory', 'import') }" :inert="on('memory', 'import') ? undefined : true" class="page" />
        <MemorySyncView v-if="seen('memory', 'sync')" :class="{ 'pg-off': !on('memory', 'sync') && warmOn('memory', 'sync'), 'pg-cold': !warmOn('memory', 'sync') }" :inert="on('memory', 'sync') ? undefined : true" class="page" />
        <MemoryLogicView v-if="seen('memory', 'logic')" :class="{ 'pg-off': !on('memory', 'logic') && warmOn('memory', 'logic'), 'pg-cold': !warmOn('memory', 'logic') }" :inert="on('memory', 'logic') ? undefined : true" class="page" />
        <!-- 提示词库五页：各页自带 .page.prompts-scope 容器（样式作用域见 styles/prompts.css）；
             页 id 与 MODULES 一一对应；prompt-detail 是隐藏页（从库/优化结果点卡片进入），不进横条菜单 -->
        <PromptsOptimizeView v-if="seen('prompts', 'optimize')" :class="{ 'pg-off': !on('prompts', 'optimize') && warmOn('prompts', 'optimize'), 'pg-cold': !warmOn('prompts', 'optimize') }" :inert="on('prompts', 'optimize') ? undefined : true" />
        <PromptsHistoryView v-if="seen('prompts', 'history')" :class="{ 'pg-off': !on('prompts', 'history') && warmOn('prompts', 'history'), 'pg-cold': !warmOn('prompts', 'history') }" :inert="on('prompts', 'history') ? undefined : true" />
        <PromptsLibraryView v-if="seen('prompts', 'library')" :class="{ 'pg-off': !on('prompts', 'library') && warmOn('prompts', 'library'), 'pg-cold': !warmOn('prompts', 'library') }" :inert="on('prompts', 'library') ? undefined : true" />
        <PromptsOnlineView v-if="seen('prompts', 'online')" :class="{ 'pg-off': !on('prompts', 'online') && warmOn('prompts', 'online'), 'pg-cold': !warmOn('prompts', 'online') }" :inert="on('prompts', 'online') ? undefined : true" />
        <PromptsSyncView v-if="seen('prompts', 'sync')" :class="{ 'pg-off': !on('prompts', 'sync') && warmOn('prompts', 'sync'), 'pg-cold': !warmOn('prompts', 'sync') }" :inert="on('prompts', 'sync') ? undefined : true" />
        <PromptsPromptDetailView v-if="seen('prompts', 'prompt-detail')" :class="{ 'pg-off': !on('prompts', 'prompt-detail') && warmOn('prompts', 'prompt-detail'), 'pg-cold': !warmOn('prompts', 'prompt-detail') }" :inert="on('prompts', 'prompt-detail') ? undefined : true" />
        <!-- 本地网关十页：页面形式照搬旧版「反代网关」七页（总览 / API Keys / 模型目录 /
             用量统计 / 自定义提供商 / 生态接入 / 网络代理）+ 路由与渠道 / 请求日志 / 接入与文档。
             各页自带 .page 容器（样式作用域见 styles/localgw.css）；
             后端 IPC 未接入时页面各自降级为「后端未就绪」占位，不影响其它模块 -->
        <LocalgwDashboardView v-if="seen('localgw', 'dashboard')" :class="{ 'pg-off': !on('localgw', 'dashboard') && warmOn('localgw', 'dashboard'), 'pg-cold': !warmOn('localgw', 'dashboard') }" :inert="on('localgw', 'dashboard') ? undefined : true" />
        <LocalgwKeysView v-if="seen('localgw', 'keys')" :class="{ 'pg-off': !on('localgw', 'keys') && warmOn('localgw', 'keys'), 'pg-cold': !warmOn('localgw', 'keys') }" :inert="on('localgw', 'keys') ? undefined : true" />
        <LocalgwModelsView v-if="seen('localgw', 'models')" :class="{ 'pg-off': !on('localgw', 'models') && warmOn('localgw', 'models'), 'pg-cold': !warmOn('localgw', 'models') }" :inert="on('localgw', 'models') ? undefined : true" />
        <LocalgwStatsView v-if="seen('localgw', 'stats')" :class="{ 'pg-off': !on('localgw', 'stats') && warmOn('localgw', 'stats'), 'pg-cold': !warmOn('localgw', 'stats') }" :inert="on('localgw', 'stats') ? undefined : true" />
        <LocalgwRoutingView v-if="seen('localgw', 'routing')" :class="{ 'pg-off': !on('localgw', 'routing') && warmOn('localgw', 'routing'), 'pg-cold': !warmOn('localgw', 'routing') }" :inert="on('localgw', 'routing') ? undefined : true" />
        <LocalgwProvidersView v-if="seen('localgw', 'providers')" :class="{ 'pg-off': !on('localgw', 'providers') && warmOn('localgw', 'providers'), 'pg-cold': !warmOn('localgw', 'providers') }" :inert="on('localgw', 'providers') ? undefined : true" />
        <LocalgwCcSwitchView v-if="seen('localgw', 'ccswitch')" :class="{ 'pg-off': !on('localgw', 'ccswitch') && warmOn('localgw', 'ccswitch'), 'pg-cold': !warmOn('localgw', 'ccswitch') }" :inert="on('localgw', 'ccswitch') ? undefined : true" />
        <LocalgwNetProxyView v-if="seen('localgw', 'netproxy')" :class="{ 'pg-off': !on('localgw', 'netproxy') && warmOn('localgw', 'netproxy'), 'pg-cold': !warmOn('localgw', 'netproxy') }" :inert="on('localgw', 'netproxy') ? undefined : true" />
        <LocalgwLogView v-if="seen('localgw', 'log')" :class="{ 'pg-off': !on('localgw', 'log') && warmOn('localgw', 'log'), 'pg-cold': !warmOn('localgw', 'log') }" :inert="on('localgw', 'log') ? undefined : true" />
        <LocalgwAccessView v-if="seen('localgw', 'access')" :class="{ 'pg-off': !on('localgw', 'access') && warmOn('localgw', 'access'), 'pg-cold': !warmOn('localgw', 'access') }" :inert="on('localgw', 'access') ? undefined : true" />
        <!-- 容器专属三板块（服务总览 / 用量中心 / 外置插件）：数据全部来自容器管理面 REST 与 localgw_* RPC，
             桌面形态拿不到 capabilities ⇒ 这些分支永远 false ⇒ 一行都不挂载 -->
        <ContainerOverviewView v-if="seen('container', 'overview')" :class="{ 'pg-off': !on('container', 'overview') && warmOn('container', 'overview'), 'pg-cold': !warmOn('container', 'overview') }" :inert="on('container', 'overview') ? undefined : true" class="page" />
        <InsightsUsageView v-if="seen('insights', 'usage')" :class="{ 'pg-off': !on('insights', 'usage') && warmOn('insights', 'usage'), 'pg-cold': !warmOn('insights', 'usage') }" :inert="on('insights', 'usage') ? undefined : true" class="page" />
        <InsightsPricingView v-if="seen('insights', 'pricing')" :class="{ 'pg-off': !on('insights', 'pricing') && warmOn('insights', 'pricing'), 'pg-cold': !warmOn('insights', 'pricing') }" :inert="on('insights', 'pricing') ? undefined : true" class="page" />
        <PluginsView v-if="seen('plugins', 'list')" :class="{ 'pg-off': !on('plugins', 'list') && warmOn('plugins', 'list'), 'pg-cold': !warmOn('plugins', 'list') }" :inert="on('plugins', 'list') ? undefined : true" class="page" />
        <!-- 各模块的配置页：右上「配置」按钮切换到这里的页面（page + cfg-body 组合出页壳与留白）；
             配置页内部的二级子板块 tab 由各 section 自己渲染 -->
        <div v-if="seen('skills', 'config')" :class="{ 'pg-off': !on('skills', 'config') && warmOn('skills', 'config'), 'pg-cold': !warmOn('skills', 'config') }" :inert="on('skills', 'config') ? undefined : true" class="page cfg-body">
          <ConfigSkillsSection />
        </div>
        <div v-if="seen('sync', 'config')" :class="{ 'pg-off': !on('sync', 'config') && warmOn('sync', 'config'), 'pg-cold': !warmOn('sync', 'config') }" :inert="on('sync', 'config') ? undefined : true" class="page cfg-body">
          <ConfigUsageSection />
        </div>
        <div v-if="seen('proxy', 'config')" :class="{ 'pg-off': !on('proxy', 'config') && warmOn('proxy', 'config'), 'pg-cold': !warmOn('proxy', 'config') }" :inert="on('proxy', 'config') ? undefined : true" class="page cfg-body">
          <ConfigProxySection />
        </div>
        <div v-if="seen('memory', 'config')" :class="{ 'pg-off': !on('memory', 'config') && warmOn('memory', 'config'), 'pg-cold': !warmOn('memory', 'config') }" :inert="on('memory', 'config') ? undefined : true" class="page cfg-body">
          <ConfigMemorySection />
        </div>
        <div v-if="seen('prompts', 'config')" :class="{ 'pg-off': !on('prompts', 'config') && warmOn('prompts', 'config'), 'pg-cold': !warmOn('prompts', 'config') }" :inert="on('prompts', 'config') ? undefined : true" class="page cfg-body">
          <ConfigPromptsSection />
        </div>
        <div v-if="seen('localgw', 'config')" :class="{ 'pg-off': !on('localgw', 'config') && warmOn('localgw', 'config'), 'pg-cold': !warmOn('localgw', 'config') }" :inert="on('localgw', 'config') ? undefined : true" class="page cfg-body">
          <ConfigLocalgwSection />
        </div>
        <!-- 兜底：当前 (模块, 页) 没有任何视图承接时的可见提示（正常路径不会出现，见 pageValid）。
             loaded 之前不渲染，避免配置异步加载的那一两帧闪一块"页面不存在" -->
        <div v-if="app.loaded && !pageValid" class="page cfg-body">
          <div class="card">
            <div class="cfg-sec-title">页面不存在</div>
            <div class="cfg-sec-sub">
              当前页面「{{ app.activePage }}」已不在「{{ app.moduleOf(app.activeModule).name }}」的页面清单里（可能来自旧版本的配置残留）。
            </div>
            <div class="cfg-sec-actions">
              <button class="btn" @click="app.setPage(app.moduleOf(app.activeModule).pages[0].id)">回到首页</button>
            </div>
          </div>
        </div>
      </div>
      <!-- 外置插件页面：内嵌在主区域，切模块或停用插件即销毁（顺带释放插件页面里的长连接）。
           地址与标题全部来自插件 manifest，主程序不认识具体插件。 -->
      <iframe
        v-if="app.pluginView"
        class="plugin-frame"
        :src="app.pluginView.url"
        :title="app.pluginView.title"
        allow="clipboard-read; clipboard-write"
      ></iframe>
    </main>
    <!-- 常驻挂载：显隐交给 el-dialog 自己管，进场动画才不会在 v-if 挂载时被跳过 -->
    <SyncDialog />
    <SkillsHelpDialog />
    <SettingsDialog />
    <MemoryDetailDrawer
      :show="memory.detailDrawerOpen"
      :id="memory.detailDrawerId"
      @close="memory.closeDetail"
      @changed="memory.onMemoryUpdated"
    />
  </div>
  </el-config-provider>
</template>
