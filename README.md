# Image Processing

> Lab for Image Processing<br>
> BSc.CSIT 5<sup>th</sup> Semester Lab Report

## Install Dependencies

> [!NOTE]
> The following packages are listed for Arch Linux. Package names may be different on other distros.

Install required packages:

```bash
sudo pacman -S --needed base-devel rustup jupyterlab pkgconf
```

Configure Rust:

```bash
rustup default stable && rustup update
```

Add additional components:

```bash
rustup component add rust-src rust-analyzer rustfmt clippy
```

Install the Rust kernel for JupyterLab:

```bash
cargo install --locked evcxr_jupyter
```

## Verify Installation and Cargo PATH

Check installed versions:

```bash
rustc --version && cargo --version && rustup show
```

Add the Cargo binary directory to your shell `PATH` if it is not already present:

```bash
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
```

## Install Rust Kernel

Register the kernel with Jupyter:

```bash
evcxr_jupyter --install
```

Verify the installed kernel:

```bash
jupyter kernelspec list
```

## Initialize Cargo Inside the Git Repository

```bash
cargo init --vcs none --name image_processing
```

## Install Rust Dependencies for Image Processing

```bash
cargo add image
cargo add imageproc
cargo add plotters
cargo add ndarray
cargo add rustfft
```

## Launch Your Project

```bash
jupyter lab
```

> [!CAUTION]
> **Disclaimer:** Based on Rust instead of Python.

---

### By AayamPokhrel
