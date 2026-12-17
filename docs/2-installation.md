# Installation

## From package

You can run the same command on a target running a redpesk OS or in the [SDK container]({% chapter_link sdk-container-doc.overview %}) (development mode).

```bash
dnf install redpak-binding
```

## From sources

When developing inside the SDK container, run the following command to install the build dependencies:

```bash
dnf builddep redpak-binding
```

Then clone and build from sources:

```bash
git clone https://github.com/redpesk-labs/redpak-binding
cd redpak-binding
export WORK_DIR="${PWD}"
mkdir build
cd build
cmake ..
make
```

> Note: To rebuild all (including application framework) from sources, please refer to this [chapter]({% chapter_link host-build-doc.build-framework-on-your-computer %}).
