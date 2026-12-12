<script setup lang="ts">
import { Code2, Zap, Monitor, Palette, Sparkles, LayoutGrid, Cpu, Accessibility, AudioWaveform, BookOpen, FileText } from 'lucide-vue-next'
import Button from './ui/Button.vue'
import ButtonGroup from './ui/ButtonGroup.vue'
import ThemeToggle from './ui/ThemeToggle.vue'
import IconGithub from './ui/IconGithub.vue'
import IconDiscord from './ui/IconDiscord.vue'
import IconWindows from './ui/IconWindows.vue'
import IconApple from './ui/IconApple.vue'
import IconLinux from './ui/IconLinux.vue'
import AnimatedLogo from './ui/AnimatedLogo.vue'
import Logo from './ui/Logo.vue'

// GitHub stats fetched 2026-08-18; crate version from crates.io.
const stats = [
  { value: '2,280', label: 'GitHub stars', star: true },
  { value: '45', label: 'contributors', star: false },
  { value: '111', label: 'forks', star: false },
  { value: 'v0.5.0', label: 'latest crate', star: false },
]

const features = [
  {
    icon: Code2,
    title: 'Declarative',
    text: 'Describe your UI in pure Rust: no DSL, no macros, no HTML. Just code.',
  },
  {
    icon: Zap,
    title: 'Reactive',
    text: 'Views bind to application state. Change the state and the UI updates itself.',
  },
  {
    icon: Monitor,
    title: 'Cross-platform',
    text: 'One codebase for Windows, macOS, and Linux, with a consistent look and feel.',
    os: true,
  },
  {
    icon: Palette,
    title: 'CSS-like styling',
    text: 'Style your app with stylesheets, hot-reloaded live while you work.',
  },
  {
    icon: Sparkles,
    title: 'Animations',
    text: 'Bring interfaces to life with built-in animation support.',
  },
  {
    icon: LayoutGrid,
    title: '50+ built-in views',
    text: 'Buttons, lists, tables, trees, textboxes and more, plus 4,250+ SVG icons from Tabler Icons.',
  },
  {
    icon: Cpu,
    title: 'GPU rendering',
    text: 'Powered by Skia, drawing only what is necessary for smooth, fast output.',
  },
  {
    icon: Accessibility,
    title: 'Accessible',
    text: 'Screen-reader support via accesskit, and localization via fluent.',
  },
  {
    icon: AudioWaveform,
    title: 'Audio plugins',
    text: 'A baseview backend for plugin UIs, used with nih-plug and truce.',
  },
]

</script>

<template>
  <header class="nav">
    <div class="container nav-inner">
      <a class="brand" href="#top">
        <img src="./assets/logo.png" alt="Vizia logo" />
        Vizia
      </a>
      <nav class="nav-group">
        <ButtonGroup>
          <Button variant="ghost" size="sm" href="https://book.vizia.dev" external>
            <BookOpen :size="15" />
            Book
          </Button>
          <Button variant="ghost" size="sm" href="https://docs.vizia.dev" external>
            <FileText :size="15" />
            Docs
          </Button>
          <Button variant="ghost" size="sm" href="https://discord.gg/aNkTPsRm2w" external>
            <IconDiscord :size="15" />
            Discord
          </Button>
        </ButtonGroup>
      </nav>
      <div class="nav-right">
        <ThemeToggle />
        <Button variant="outline" size="sm" href="https://github.com/vizia/vizia" external>
          <IconGithub :size="14" />
          GitHub
        </Button>
      </div>
    </div>
  </header>

  <main id="top">
    <!-- HERO -->
    <section class="hero">
      <div class="container">
        <AnimatedLogo class="hero-mark" :size="92" />
        <h1>
          Declarative desktop UI,<br />
          <span class="accent">in pure Rust.</span>
        </h1>
        <p class="hero-sub">
          Vizia is a declarative, reactive GUI framework for the Rust programming language.
          Describe your interface in code, bind it to state, and let Vizia handle the rest,
          on Windows, macOS, and Linux.
        </p>
        <div class="hero-ctas">
          <Button variant="outline" size="lg" href="https://github.com/vizia/vizia" external>
            <IconGithub :size="20" />
            GitHub
          </Button>
          <Button variant="outline" size="lg" href="https://discord.gg/aNkTPsRm2w" external>
            <IconDiscord :size="20" />
            Join the Discord
          </Button>
          <Button variant="primary" size="lg" href="https://book.vizia.dev" external>Get started</Button>
        </div>
        <div class="stats">
          <div class="stat" v-for="s in stats" :key="s.label">
            <div class="value">
              <svg
                v-if="s.star"
                width="16"
                height="16"
                viewBox="0 0 24 24"
                fill="#f59e0b"
                aria-hidden="true"
              >
                <path
                  d="M12 .587l3.668 7.431 8.2 1.192-5.934 5.787 1.4 8.168L12 18.896l-7.334 3.863 1.4-8.168L.132 9.21l8.2-1.192z"
                />
              </svg>
              {{ s.value }}
            </div>
            <div class="label">{{ s.label }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- SCREENSHOT -->
    <section class="hero-shot">
      <div class="container">
        <div class="shot-frame">
          <div class="shot-bar">
            <span class="dot"></span><span class="dot"></span><span class="dot"></span>
            <span class="url">cargo run --release -p widget_gallery</span>
          </div>
          <img src="./assets/widget-gallery.png" alt="Vizia widget gallery screenshot" />
        </div>
      </div>
    </section>

    <!-- FEATURES -->
    <section class="section features">
      <div class="container">
        <div class="section-head">
          <h2>Everything you need to ship a desktop app</h2>
        </div>
        <div class="features-grid">
          <div class="feature" v-for="f in features" :key="f.title">
            <component v-if="!f.os" :is="f.icon" class="feature-icon" :size="19" />
            <span v-else class="os-row">
              <IconWindows :size="18" />
              <IconApple class="os-apple" :size="18" />
              <IconLinux :size="18" />
            </span>
            <h3>{{ f.title }}</h3>
            <p>{{ f.text }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CODE -->
    <section class="section code-section">
      <div class="container code-wrap">
        <figure class="code-block">
          <div class="code-head">counter.rs · the classic counter example</div>
          <pre><code><span class="k">use</span> vizia::prelude::*;

<span class="k">pub struct</span> AppData {
    count: Signal&lt;i32&gt;,
}

<span class="k">pub enum</span> AppEvent {
    Increment,
}

<span class="k">impl</span> Model <span class="k">for</span> AppData {
    <span class="k">fn</span> <span class="t">event</span>(&amp;<span class="k">mut self</span>, _: &amp;<span class="k">mut</span> EventContext, event: &amp;<span class="k">mut</span> Event) {
        event.map(|app_event, _| <span class="k">match</span> app_event {
            AppEvent::Increment =&gt; <span class="k">self</span>.count.update(|count| *count += 1),
        });
    }
}

<span class="k">fn</span> <span class="t">main</span>() -&gt; Result&lt;(), ApplicationError&gt; {
    Application::new(|cx| {
        Window::new(cx, |cx| {
            <span class="k">let</span> count = Signal::new(0);
            AppData { count }.build(cx);

            HStack::new(cx, |cx| {
                Button::new(cx, |cx| Label::new(cx, <span class="s">"Increment"</span>))
                    .on_press(|cx| cx.emit(AppEvent::Increment));
                Label::new(cx, count).width(Pixels(50.0)).live(Live::Polite);
            })
            .height(Stretch(1.0))
            .alignment(Alignment::Center)
            .gap(Pixels(50.0));
        })
        .title(<span class="s">"Counter"</span>)
        .inner_size((400, 100));
    })
    .run()
}</code></pre>
        </figure>
        <div class="code-side">
          <h3>State in, UI out</h3>
          <img class="counter-shot" src="./assets/counter.png" alt="Vizia counter example screenshot" />
          <span class="run"><span class="arrow">›</span> cargo run --release --example counter</span>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="section cta">
      <div class="container">
        <div class="cta-panel">
          <h2>Ready to build something?</h2>
          <p>Add Vizia to your project and follow the book to ship your first window today.</p>
          <div class="cta-install"><span class="prompt">$</span> <span class="cmd">cargo add vizia</span></div>
          <div class="cta-actions">
            <Button variant="primary" href="https://book.vizia.dev" external>Read the book</Button>
            <Button variant="outline" href="https://github.com/vizia/vizia" external>
              <IconGithub :size="18" />
              View source on GitHub
            </Button>
            <Button variant="outline" href="https://discord.gg/aNkTPsRm2w" external>
              <IconDiscord :size="18" />
              Join the Discord
            </Button>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-inner">
      <div class="footer-brand">
        <Logo :size="22" />
        Vizia · declarative GUI for Rust
      </div>
      <ul class="footer-links">
        <li><a href="https://github.com/vizia/vizia">GitHub</a></li>
        <li><a href="https://book.vizia.dev">Book</a></li>
        <li><a href="https://docs.vizia.dev">Docs</a></li>
        <li><a href="https://crates.io/crates/vizia">crates.io</a></li>
        <li><a href="https://discord.gg/aNkTPsRm2w">Discord</a></li>
      </ul>
      <div class="footer-note">MIT License · Logo by Lunae Somnia</div>
    </div>
  </footer>
</template>
