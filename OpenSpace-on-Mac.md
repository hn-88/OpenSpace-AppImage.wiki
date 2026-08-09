OpenSpace documentation is at https://docs.openspaceproject.com/

Running Windows and Linux builds of OpenSpace on Virtual Machines on MacOS - [some documentation is below](#running-openspace-on-vms-in-macos).

Some Mac-specific documentation is below. Currently this repository offers "minimal zip file" downloads for Mac. Please note that OpenSpace and its dependencies will use quite a few GB of space. Just a bare minimum install may take up to 5 or 10 GB of space on your Macintosh HD main disk, and an additional 7 to 10 GB in the volume where you unzip the OpenSpace app if you use the default profile.

Please download and unzip the [zip file](https://github.com/hn-88/OpenSpace-AppImage/releases/download/daily-MacOS-app-single-precision/OpenSpace-AppleSilicon-mac.zip). 

**NOTE:** Please do not drag the `OpenSpace.app` into the Applications folder as is common with other apps. OpenSpace.app needs to remain in the bin directory inside the OpenSpace directory where you unzipped it, where it can write other files like log files and sync data files.

Run the `Start-OpenSpace.command` which is located in the bin folder inside the OpenSpace folder, directly by double-clicking on it. (Double-clicking on the `OpenSpace.app` may not work.)

### _The instructions below are for the [earlier build](https://github.com/hn-88/OpenSpace-AppImage/releases/download/daily-MacOS-app-single-precision/OpenSpace-minimal-daily-mac.zip) which did not have dependencies bundled_.
_Please first install homebrew by seeing the instructions at https://brew.sh/_

_Then install the OpenSpace dependencies by going to the terminal and entering_
```
brew install glm glew boost freeimage mpv vulkan-headers vulkan-loader brotli qt@6
# We also need gdal 3.12.1, but the latest stable is > 3.13 so,
# a possible workaround - suggested by Gemini below.

If 3.12.1 was previously published as the primary gdal package
in Homebrew, the brew extract method is exactly what you should use.

Here is how brew extract works: it searches Homebrew’s Git commit history for
the exact point in time when gdal was at version 3.12.1. It then pulls that
historical configuration file and places it into your local tap as gdal@3.12.1.

How to do it:

Step 1: Force Homebrew to download the Git history Run this command. It might
take a minute or two because it has to download the history of all Homebrew
packages - more than 1 GB of data:

brew tap --force homebrew/core

Step 2: Verify the log works now Now that you have the history, try the log
command again just to be sure:

brew log --oneline gdal | grep "3.12.1"

(If it returns some commit hashes like 
brew log --oneline gdal | grep "3.12.1"
0f41b1b8e28 gdal: update 3.12.1_4 bottle.
e2326ef59af gdal: update 3.12.1_3 bottle.
f31c5f95ac2 gdal: update 3.12.1_2 bottle.
40dbc002033 gdal: update 3.12.1_1 bottle.
504549d9c6c gdal: update 3.12.1 bottle.
2d20d1f26fb gdal 3.12.1
you are good to go!)

Step 3: Create your tap and extract Now you can safely run the extraction
process:

brew tap-new $USER/local-tap
# this has to be done only once
brew extract --version=3.12.1 gdal $USER/local-tap
brew install gdal@3.12.1

Keep in mind: Extracted historical formulae do not have pre-compiled
    "bottles" (binaries) available for download anymore. Running brew install
    gdal@3.12.1 will compile GDAL from source on your machine, which will take a
    few minutes.

```


_Please download and unzip the  zip file. Run the OpenSpace.app which is located in the bin folder inside the OpenSpace folder, directly by double-clicking on it. _

_You will then be asked to permit running this app from an unknown publisher - please see https://github.com/hn-88/OpenSpace-AppImage/wiki/How-to-run-unsigned-apps-on-Mac ._

_It is likely that immediately after allowing OpenSpace to run, double-clicking the app file may still not allow it to run. In that case, run it for the first time using the terminal. You can also run using the terminal if you wish to see diagnostic terminal messages. To run from the terminal, change the directory with cd into the bin directory, and then run `OpenSpace.app/Contents/MacOS/OpenSpace` from the terminal. For example,_
_```_
_cd Downloads_
_cd OpenSpace-minimal-daily-mac_
_cd bin_
_OpenSpace.app/Contents/MacOS/OpenSpace_
_``` _
_It is possible that building (compiling) the app on your own computer may be required to allow the "double-click to run" functionality. It may be also possible that you can create a script which can run OpenSpace for you on double-clicking the script._

_An interactive script which allows you to build OpenSpace on your Mac is made available at https://github.com/hn-88/OpenSpace-AppImage/blob/main/MacOS-patches/download-patch-build-OpenSpace.sh_

_Please note the points at https://github.com/hn-88/OpenSpace-single-precision/wiki/3.-Accuracy-loss-tests  . _ 

Please note all the issues at https://github.com/hn-88/OpenSpace-AppImage/issues?q=is%3Aissue%20state%3Aopen%20Mac

**Please note** - OpenSpace attempts to download many GB of data depending on the profile selected on launch. If you wish to download a large part of the data as a single zip file download, please download the [OpenSpace-0.21.3.zip](https://data.openspaceproject.com/release/0.21.3/OpenSpace-0.21.3.zip) zip file from the Windows download and copy the sync folder into the sync folder inside your MacOS OpenSpace install. You can also set the `OPENSPACE_SYNC` environment variable to point to the large `sync` directory (which would be the `user/sync` directory inside the downloaded unzipped directory). But OpenSpace will not read the environment variable set in the terminal if it is launched by double-clicking, so you need to launch from the terminal, like
```
export OPENSPACE_SYNC=/Users/user/Downloads/OpenSpace-0.21.3/sync
cd OpenSpace-minimal-mac
cd bin
./OpenSpace.app/Contents/MacOS/OpenSpace
```

## Running OpenSpace on VMs in MacOS

| Virtualizing software | Operating System | OpenSpace version tested | Frames per second | Brief howto and notes |
|-----------------------|------------------|--------------------------|-------------------|-----------------------|
| VMware Fusion 26H1 | Windows 11 ARM | 0.21.4 official Windows x64 build | 🟢Default scene view 25 fps / 15 fps min | Install VMware Tools and enable 3D acceleration. Atmosphere renders OK. |
| VMware Fusion 26H1 | Windows 11 ARM | 0.22.0 official Windows x64 build | 🔴Crashes due to memory allocation error unrelated to OpenGL. | Install VMware Tools and enable 3D acceleration. |
| VMware Fusion 26H1 | Ubuntu 24.04 ARM | 0.22.0+ ARM Deb | 🟢Default scene view 25 fps / 15 fps min | Install open-vm-tools and enable 3D acceleration. |
| UTM 4.7 | Ubuntu 24.04 ARM | 0.21.4+ ARM Deb | 🔴Any asset with a globe crashes | Use VirtIO GPU with VirGL. |
| UTM 4.7 | Ubuntu 24.04 ARM | 0.22.0+ ARM Deb |🟡12 fps / 3 fps min | Disable 3D acceleration and use Mesa software rendering with `MESA_GL_VERSION_OVERRIDE=4.6 MESA_GLSL_VERSION_OVERRIDE=460 openspace`. Atmosphere renders OK, but Molecule module is not available. |
| VMware Fusion 26H1 | Windows 11 ARM | 🟡0.21.3+ "single precision" x64 build | 🟢Default scene view 50 fps / 15 fps min | Install VMware Tools and enable 3D acceleration. 🔴Atmosphere does not render correctly. |
| No virtualization | MacOS 26 | 🟡0.21.3+ "single precision" MacOS ARM build | 🟢Default scene view 50 fps / 15 fps min | Install homebrew and required packages, need to run the executable from the Terminal. 🔴Atmosphere does not render correctly. |

## VMWare vs UTM vs Parallels etc

I asked Gemini and Claude the same question, and both of them gave similar answers.

_On VMWare Fusion, if I run Ubuntu with open-vm-tools installed, I get OpenGL 4.5 support, with graphics acceleration. This does not break even when invoking calls which the MacOS host does not handle, like calls to <double> types in shaders - just slows down and does some processing on CPU, I guess._ 

_On UTM instead of VMWare Fusion, is there some way to get a similar performance? If yes, what sort of driver combination should I use?_

Gemini's detailed answer - 

The short answer is **no, UTM currently cannot perfectly match VMware Fusion’s hybrid performance, specific OpenGL 4.5 support, and graceful CPU fallback for unsupported hardware features.**

Here is a breakdown of why this happens, how the technologies differ, and the **best possible configuration** you can use in UTM to get as close as possible.

### Why VMware Fusion behaves this way
Apple Silicon GPUs **do not** possess hardware support for double-precision floats (`fp64`) or certain other legacy OpenGL features (like geometry shaders). 

VMware has spent over a decade writing a proprietary 3D translation layer (`vmwgfx` in the Linux guest -> Metal in the macOS host). When your code asks for OpenGL 4.5 features or `<double>` types in shaders, VMware's driver recognizes that Apple Silicon can't do it natively. It cleverly intercepts those specific calls and offloads them to software/CPU emulation (LLVM) while keeping the rest of the graphics pipeline on the hardware GPU. This prevents crashes, at the cost of the slowdown you noticed.

### Why UTM struggles with this
UTM is an interface for two different backends: **QEMU** and **Apple Virtualization Framework (AVF)**. Neither possesses VMware's clever hybrid fallback mechanism.
1. **QEMU (via `virglrenderer`):** Translates Linux OpenGL calls to the macOS host's native OpenGL. Apple deprecated OpenGL years ago and capped it at version 4.1. Therefore, `virgl` on Mac is buggy, slow, and cannot expose OpenGL 4.5. If you call an unsupported shader, it usually crashes or fails to compile.
2. **Apple Virtualization Framework (AVF):** Uses Apple's Paravirtualized Graphics (PVG). While very fast for basic desktop rendering (Wayland/X11), Apple’s translation layer dictates what the Linux guest can do. Apple does not currently implement seamless software fallback for missing hardware features like `fp64`. 

---

### The Best Driver Combination for UTM

If you want to use UTM, you must abandon the legacy QEMU backend and use Apple's framework. To get hardware acceleration that is relatively stable, use this combination:

**1. UTM Virtual Machine Settings:**
*   **Engine:** Check the box for **"Use Apple Virtualization"** (Do *not* use QEMU).
*   **Display:** Ensure **"Enable GPU Acceleration"** is checked (this utilizes Virtio-GPU talking to Apple's PVG).
*   **OS:** Use a modern Linux distro like **Ubuntu 24.04** (or anything with Linux Kernel 6.2+ and modern Mesa drivers, which are required to talk to Apple's paravirtualized graphics).

**2. What to expect from this setup:**
*   **Performance:** UI interactions, web browsers, and basic 3D will be incredibly smooth and native-feeling (often smoother than VMware for basic 2D desktop use).
*   **OpenGL Version:** You will likely be limited to **OpenGL 4.1** (or OpenGL ES 3.1). 
*   **Shader Limitations:** If your code invokes `<double>` or features missing from Apple's translation layer, the shader compiler will throw an error, or the app will crash. It will *not* gracefully fall back to the CPU like VMware does.

### The "Full Compatibility" Alternative on UTM (Pure CPU)

If you *must* use UTM, and your absolute priority is running OpenGL 4.5 code with `fp64` shaders (and you don't care about real-time framerates), you can bypass the virtual GPU entirely and force Linux to use **LLVMpipe** (pure software rendering). 

LLVMpipe supports OpenGL 4.5 fully because it runs entirely on the CPU. 

To run your specific application this way in UTM, launch it from the terminal using this environment variable:
`LIBGL_ALWAYS_SOFTWARE=1 ./your_application`

*Note: Unlike VMware, which only uses the CPU for the missing pieces (the `double` calculations), this command forces the **entire** graphics pipeline onto the CPU. It will be universally slow, but it won't crash.*

### Summary
If your workflow relies on heavy 3D rendering that uses OpenGL 4.5 and legacy features like `fp64` shaders, **stick with VMware Fusion**. VMware's proprietary `vmwgfx` translation layer is currently unmatched on Apple Silicon when it comes to gracefully handling complex, unsupported OpenGL edge cases.

_What about Parallels Desktop or any other virtualization software on Apple_
_Silicon Mac host? Can any of them do what VMWare does, or better OpenGL support,_
_like OpenGL 4.6 with GPU support for those calls supported on Mac, and_
_auto-failover to CPU for those calls not supported on Mac?_

The definitive answer is **no. Currently, neither Parallels Desktop nor any other macOS virtualization tool can match VMware Fusion’s specific capability** of exposing OpenGL 4.5/4.6, hardware-accelerating what Apple Silicon supports, and auto-failing over to CPU/software rendering for what it doesn't.

Here is a deep dive into why VMware is unique in this space, how Parallels compares, and the only other place where you will see this kind of graphics "magic" on Apple Silicon.

---

### Why Parallels Desktop Cannot Do This
Parallels Desktop is arguably the best virtualization software for **Windows** on Apple Silicon, but its **Linux** 3D support is a different story. 

1. **OpenGL Version Limit:** Parallels’ Linux guest drivers currently cap out at **OpenGL 4.1**. They do not expose OpenGL 4.5 or 4.6.
2. **Translation Focus:** Parallels has heavily invested their R&D into translating Windows DirectX 11/12 to Apple’s Metal API. Their Linux 3D driver is much simpler. 
3. **No Hybrid Fallback:** If you pass a shader instruction that the Apple Silicon GPU natively lacks (like `fp64`), Parallels does not have the sophisticated guest-to-host intercept mechanism to offload *just that instruction* to the CPU. It will simply fail to compile the shader or crash the application.

### Why VMware Fusion is Unique (The "Mesa" Advantage)
To understand why VMware can do this, you have to look at how Linux renders graphics. 

VMware doesn't just write hypervisors; **VMware has historically employed some of the core developers of Mesa** (the open-source Linux graphics stack). Over a decade ago, VMware created the `vmwgfx` driver and the SVGA3D protocol, which are built directly into the Linux kernel and the Gallium3D architecture. 

Because VMware's driver is deeply integrated into Linux’s Gallium3D state tracker, it is incredibly "smart." 
* When your Linux app asks for OpenGL 4.5, Mesa processes it. 
* The driver checks the macOS host (via VMware's hypervisor) and realizes, *"The Apple GPU cannot handle double-precision floats natively."*
* Instead of crashing, VMware's Mesa driver intercepts that specific shader instruction, uses software algorithms (LLVM/CPU) to calculate it, and then feeds the result back into the hardware-accelerated pipeline. 

No other hypervisor on macOS has this level of custom, intelligent integration inside the Linux graphics stack. Other tools (like UTM, Docker, OrbStack) use Apple's Virtualization Framework, which completely hands over graphics management to Apple, and Apple has not built these fallbacks.

---

### The One Alternative: Asahi Linux (Bare Metal, not Virtualized)
If you want **full OpenGL 4.6** and **Vulkan 1.3** support on an Apple Silicon Mac, with intelligent workarounds for missing Apple hardware features, there is only one other project doing it: **Asahi Linux**.

Asahi is a project to run Linux natively (bare-metal dual boot, not a VM) on Apple Silicon. 
Alyssa Rosenzweig and the Asahi team wrote a custom Mesa driver (the `asahi` driver). They faced the exact same problem VMware did: Apple GPUs do not have hardware geometry shaders, tessellation, or `fp64` (double-precision) support.

**How Asahi solved it:**
Instead of failing over to the main CPU like VMware, the Asahi driver uses **"Shader Lowering."** When you send an `fp64` command, their driver rewrites the code on the fly to emulate the math using a complex web of 32-bit GPU instructions (Compute Shaders). 

As a result, Asahi Linux achieved official **OpenGL 4.6 conformity** on Apple Silicon—something macOS itself doesn't even have.

### Summary
*   **Parallels Desktop:** Capped at OpenGL 4.1 in Linux. No hybrid CPU failover for complex shaders. Will crash or fail.
*   **UTM / QEMU / Apple Virtualization:** Capped at OpenGL 4.1. Relies on Apple's frameworks, which lack fallback emulation for missing hardware features.
*   **VMware Fusion:** The **only** virtualization software on macOS with a custom Linux driver smart enough to offer OpenGL 4.5 and hybrid CPU fallback.
*   **Asahi Linux (Bare Metal):** The only way to get full OpenGL 4.6 and Vulkan 1.3 on Mac hardware, utilizing brilliant software-emulation workarounds directly on the GPU.

If you must stay inside macOS and virtualize Linux for OpenGL 4.5 development/rendering, **do not switch from VMware Fusion**. You already have the best (and only) tool for that specific job.

_Can we run UTM with Apple virtualization, and an Asahi linux guest OS?_

The short answer is **no, doing this will not give you Asahi’s advanced OpenGL 4.6 graphics support.** 

While you could technically install the *operating system* (Fedora Asahi Remix) inside a UTM virtual machine, **you would lose all of Asahi's graphics magic the moment it runs in a VM.** It would behave exactly like a standard, vanilla Fedora VM, capped at OpenGL 4.1.

Here is the technical reason why this happens, and why virtualization fundamentally breaks Asahi's graphics solution.

### Bare-Metal Hardware vs. Paravirtualized Graphics
The magic of Asahi Linux’s OpenGL 4.6 and Vulkan 1.3 support lives in a custom, reverse-engineered Mesa driver (the `asahi` driver). 

**How Asahi works natively:**
When you boot Asahi directly on the Mac (bare metal), the `asahi` driver talks **directly to the physical Apple Silicon GPU hardware**. Because it controls the hardware directly, it can intercept unsupported commands (like `fp64` doubles) and rewrite them on the fly using complex Compute Shaders before sending them to the GPU. 

**How UTM (Apple Virtualization Framework) works:**
When you run Linux inside UTM via Apple Virtualization, the guest operating system **does not see the physical Apple Silicon GPU**. 
Instead, Apple inserts a "fake" virtual graphics card called a **Virtio-GPU**.
1. Linux sends graphics commands to this virtual GPU.
2. Apple’s Virtualization Framework takes those commands, translates them, and passes them to macOS.
3. macOS then renders them using Metal. 

### Why Asahi fails in a VM
Because the Asahi Linux guest in UTM only sees a generic "Virtio-GPU," its specialized `asahi` Apple GPU driver **cannot load**. The driver looks for physical Apple Silicon hardware, doesn't find it, and falls back to standard virtualized graphics. 

At that point, your graphics are being handled entirely by Apple's translation layer (Paravirtualized Graphics / PVG). And because Apple’s translation layer dictates the rules, you are immediately downgraded back to **OpenGL 4.1** without any CPU failover or shader lowering.

### Can we bypass Apple's translation? (GPU Passthrough)
In the PC world, if you want a VM to have direct access to a graphics card, you use a technique called **PCIe GPU Passthrough** (VFIO). This hands the physical GPU directly to the virtual machine, bypassing the host OS entirely.

**Apple Silicon does not support this.** The GPU is integrated directly into the SoC (System on a Chip) and shares unified memory with the CPU. macOS cannot "detach" the GPU and hand it directly to a virtual machine. 

### The Bottom Line
1. **Asahi's graphics magic** relies entirely on having raw, direct, bare-metal access to the physical Apple Silicon GPU.
2. **macOS Virtualization** strictly prohibits direct access to the GPU, forcing all VMs to use a paravirtualized middleman.
3. Therefore, Asahi’s custom drivers cannot function inside UTM, Parallels, or VMware.

If you want Asahi's OpenGL 4.6/Vulkan 1.3 support, you **must** dual-boot it natively on the hardware. If you must remain inside macOS, your current **VMware Fusion setup remains the absolute best and only way** to get OpenGL 4.5 with CPU failover for unsupported shaders on an Apple Silicon Mac.
