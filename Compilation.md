# Compilation

## Table of content

For now the only way to build it, is using `cmake`. I start using `sh` and then implement cmake to simplify everything it would be a shame to continue using `shell` when cmake exist and works on **every plateform**.

## CMake

### (Linux/Macos) cmd based

1. Move to the `build` folder.

```sh
  pwd #/Users/username/[...]/PERRY
  cd project
  
  mkdir build
  cd build
```

2. Cmake it :D

```sh
  cmake ..
```

3. Build it

```sh
  cmake --build .
```

4. Run it

```sh
  ./app
```

5. Enjoy it 
