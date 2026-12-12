# rust-problem-matchers

GitHub Action to setup [Problem Matchers](https://github.com/actions/toolkit/blob/1cc56db0ff126f4d65aeb83798852e02a2c180c3/docs/problem-matchers.md) for Rust.

Setting this action will automatically annotate errors from Rust toolchain on GitHub Actions.

![screenshot](/images/screenshot.png)

## Usage

Add this action before running Rust toolchain:

```yaml
- uses: r7kamura/rust-problem-matchers@v1
```
