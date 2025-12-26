Original project: https://github.com/bitsandbytes-foundation/bitsandbytes

How to build:

1. cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCOMPUTE_BACKEND=hip -DGPU_TARGETS="gfx1102;gfx1103"

2. cmake --build build -j$(nproc)

3. pip install scikit_build_core && pip install -e . --no-build-isolation --force-reinstall --no-deps
