# `xauth-captcha` (Rust Crate)

Lightweight, dependency-minimal Rust CAPTCHA image generator with 10 bundled TrueType fonts, dynamic row/column grid layout, zero-dependency Bresenham noise lines/dots, and optional sine-wave distortion.

- **Repository:** [newlandpe/xauth-captcha](https://github.com/newlandpe/xauth-captcha)

## Usage

```rust
use xauth_captcha::{CaptchaBuilder, CaptchaConfig};

fn main() {
    let (text, image) = CaptchaBuilder::new()
        .width(256)
        .height(80)
        .length(6)
        .build();

    let config = CaptchaConfig::default();
    let (_cfg_text, _cfg_image) = CaptchaBuilder::from_config(&config).build();

    image.save("captcha_output.png").unwrap();
    println!("Generated CAPTCHA: {}", text);
}
```

## `CaptchaConfig` Reference

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `u32` | `128` | Image width in pixels |
| `height` | `u32` | `128` | Image height in pixels |
| `length` | `usize` | `5` | Number of characters |
| `charset` | `Option<String>` | `None` | Custom alphabet (default: `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` — avoids `0`/`O`, `1`/`I`) |
| `noise_dots` | `Option<usize>` | `None` (`65`) | Number of random RGB dots |
| `noise_lines` | `Option<usize>` | `None` (`30`) | Number of Bresenham lines |
| `enable_wave` | `bool` | `false` | Apply sine-wave distortion |

Run the included sample with `cargo run --example simple`.
