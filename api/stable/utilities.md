# Utilities

The stable API provides various utility functions and types for working with
tensors and CUDA operations.

## Dispatcher

Include `torch/csrc/stable/dispatcher.h` to call the dispatcher directly (available
in PyTorch 2.16+ headers). `torch/csrc/stable/ops.h` also includes this header.

inline AOTITorchError torch::stable::call_dispatcher(const char *op_name, const char *overload_name, StableIValue *stack)

Calls a PyTorch dispatcher overload with a stack of StableIValues.

The caller boxes arguments in schema order and provides space for the larger of the number of arguments and returns. The call replaces the stack with boxed returns: ret0 at index 0, ret1 at index 1, and so on. Owning arguments transfer to libtorch, so do not unbox, reuse, or free input values. On failure, partially consumed inputs may leak. The caller owns returned values and must unbox them.

TORCH_TARGET_VERSION (or the build version when no target is defined) selects the C dispatcher API: targets >=2.16 call torch_call_dispatcher_v2; targets 2.10-2.15 call torch_call_dispatcher (v1); target 2.9 calls aoti_torch_call_dispatcher. V2 receives build and effective target metadata; v1 receives only build; the AOTI entrypoint receives neither.

Minimum compatible version: PyTorch 2.9. Build time minimum version: PyTorch 2.16.

Parameters:

- **op_name** - Qualified operator name, e.g. "aten::add".
- **overload_name** - Overload name, e.g. "Tensor", or "" for the default.
- **stack** - Boxed arguments on input; boxed returns on success.

Returns:

AOTITorchError; check it with STABLE_TORCH_ERROR_CODE_CHECK.

## DeviceGuard Class

class DeviceGuard

A stable ABI version of [c10::DeviceGuard](../c10/guards.html#PyTorchclassc10_1_1_device_guard).

RAII class that sets the current device to the specified device index on construction and restores the previous device on destruction.

Minimum compatible version: PyTorch 2.9.

Public Functions

inline explicit DeviceGuard(DeviceIndex device_index)

Constructs a DeviceGuard that sets the current device.

Minimum compatible version: PyTorch 2.9.

Parameters:

**device_index** - The device index to set as the current device.

inline void set_index(DeviceIndex device_index)

Changes the current device to the specified device index.

Minimum compatible version: PyTorch 2.9.

Parameters:

**device_index** - The new device index to set.

inline DeviceIndex torch::stable::accelerator::getCurrentDeviceIndex()

Gets the current device index.

Returns the index of the currently active device for the accelerator.

Minimum compatible version: PyTorch 2.9.

Returns:

The current device index.

**Example:**

```
{
 torch::stable::accelerator::DeviceGuard guard(1);
 // Operations here run on device 1
}
// Previous device is restored
```

## Generator Class

class Generator

An ABI stable wrapper around a PyTorch Generator.

Modeled after at::Generator. Copies share the same underlying RNG state.

Minimum compatible version: PyTorch 2.13.

Public Functions

inline explicit Generator(AtenGeneratorHandle gen)

Constructs a Generator from an existing AtenGeneratorHandle.

Steals ownership of the provided AtenGeneratorHandle.

Minimum compatible version: PyTorch 2.13.

Parameters:

**gen** - The AtenGeneratorHandle to wrap. Ownership is transferred to this Generator.

inline AtenGeneratorHandle get() const

Returns a borrowed reference to the underlying AtenGeneratorHandle.

Minimum compatible version: PyTorch 2.13.

Returns:

The underlying AtenGeneratorHandle.

[Device](operators.html#_CPPv4N5torch6stable6DeviceE) device() const

Returns the device of the generator.

Minimum compatible version: PyTorch 2.13.

Returns:

The [Device](operators.html#PyTorchclasstorch_1_1stable_1_1_device) on which the generator resides.

## SymInt Class

class SymInt

Opaque owning transport for numeric or symbolic integers through the dispatcher.

Stores an inline integer or one owned heap reference; node encoding is private to libtorch.

Minimum compatible version: PyTorch 2.16. Build time minimum version: PyTorch 2.16.

Use maybe_as_int() to retrieve a concrete value without adding a guard. Use guard_int(**FILE**, **LINE**) to explicitly materialize a symbolic value. raw_word() returns raw encoded bits borrowing the owned reference, not an integer value. release() transfers ownership of the encoded word to the caller.

Box with from(sym), not from(sym.raw_word()): boxing borrowed bits as an integer does not acquire a reference. SymInt(other.raw_word()) also interprets the word as a numeric input, not as an existing node. Copy other to share ownership, or use reclaim() only for a word whose reference has been transferred to you.

Public Functions

SymInt() = default

Constructs inline zero, with no reference to own.

inline SymInt(int64_t value)

Treats value as a numeric integer, not an encoded pointer word.

Owns a new constant node below -2^62; otherwise stores the value inline.

inline SymInt(const SymInt &other)

Shares other's node, acquiring another reference if heap allocated.

inline SymInt(SymInt &&other) noexcept

Transfers ownership without incref and leaves other as inline zero.

inline SymInt &operator=(const SymInt &other)

Copies other, acquiring its reference and releasing the previous one.

inline SymInt &operator=(SymInt &&other) noexcept

Transfers ownership from other, releasing any displaced reference.

inline ~SymInt()

Releases the owned reference, if any.

inline std::optional<int64_t> maybe_as_int() const

Returns the integer if known without adding a guard, or std::nullopt otherwise.

A runtime hint alone does not make a symbolic value concrete.

inline int64_t guard_int(const char *file, int64_t line) const

Returns the concrete value, guarding a symbolic value if possible and throwing otherwise.

Pass `__FILE__` and `__LINE__` for guard diagnostics.

inline int64_t raw_word() const

Borrows the word; copying it does not acquire another reference.

inline int64_t release()

Returns the encoded word and resets this value to zero.

If the word owns a heap reference, adopt it with reclaim() or release it with torch_decref_symint(); discarding the word leaks that reference.

Public Static Functions

static inline SymInt reclaim(int64_t word)

Adopts word without incref; the caller gives up its reference.

Use the copy constructor to share another SymInt's reference.

## Gradient Mode

struct GradMode

ABI-stable counterpart to c10::GradMode in c10/core/GradMode.h.

Queries and sets reverse-mode AD on the current thread.

Minimum compatible version: PyTorch 2.9. Build time minimum version: PyTorch 2.17.

Public Static Functions

static inline bool is_enabled()

Returns whether reverse-mode AD is enabled on the current thread.

static inline void set_enabled(bool enabled)

Enables or disables reverse-mode AD on the current thread.

struct AutoGradMode

ABI-stable counterpart to c10::AutoGradMode in c10/core/GradMode.h.

Enables or disables reverse-mode AD for the current scope.

Restores the previous mode on destruction. Destroy guards on the thread that created them, in reverse construction order.

Minimum compatible version: PyTorch 2.9. Build time minimum version: PyTorch 2.17.

Subclassed by torch::stable::NoGradGuard

Public Functions

inline AutoGradMode(bool enabled)

AutoGradMode(const AutoGradMode&) = delete

AutoGradMode(AutoGradMode&&) = delete

AutoGradMode &operator=(const AutoGradMode&) = delete

AutoGradMode &operator=(AutoGradMode&&) = delete

inline ~AutoGradMode()

Public Members

bool prev_mode

struct NoGradGuard : public torch::stable::AutoGradMode

ABI-stable counterpart to c10::NoGradGuard in c10/core/GradMode.h.

Disables reverse-mode AD without affecting forward-mode AD.

Restores the previous mode on destruction. Destroy guards on the thread that created them, in reverse construction order.

Minimum compatible version: PyTorch 2.9. Build time minimum version: PyTorch 2.17.

Public Functions

inline NoGradGuard()

struct AutoFwGradMode

ABI-stable counterpart to c10::AutoFwGradMode in c10/core/GradMode.h.

Enables or disables forward-mode AD for the current scope.

Restores the previous mode on destruction. Destroy guards on the thread that created them, in reverse construction order.

Minimum compatible version: PyTorch 2.17. Build time minimum version: PyTorch 2.17.

Public Functions

inline AutoFwGradMode(bool enabled)

AutoFwGradMode(const AutoFwGradMode&) = delete

AutoFwGradMode(AutoFwGradMode&&) = delete

AutoFwGradMode &operator=(const AutoFwGradMode&) = delete

AutoFwGradMode &operator=(AutoFwGradMode&&) = delete

inline ~AutoFwGradMode()

Public Members

bool prev_mode

## InferenceMode Class

class InferenceMode

ABI-stable counterpart to c10::InferenceMode in c10/core/InferenceMode.h.

Preserves the thread-local RAII behavior of c10::InferenceMode. Destroy guards on their creating thread, in reverse construction order.

The stable wrapper owns a heap-allocated guard through an opaque handle. Construction can throw if allocation fails.

Minimum compatible version: PyTorch 2.16. Build time minimum version: PyTorch 2.16.

Public Functions

inline InferenceMode(bool enabled = true)

Sets inference mode on the current thread.

InferenceMode(const InferenceMode&) = delete

InferenceMode(InferenceMode&&) = delete

InferenceMode &operator=(const InferenceMode&) = delete

InferenceMode &operator=(InferenceMode&&) = delete

inline ~InferenceMode()

Restores the previous thread-local state.

Public Static Functions

static inline bool is_enabled()

Returns whether inference mode is enabled on the current thread.

## Stream

class Stream

Public Functions

explicit Stream() = delete

inline explicit Stream(StreamHandle stream)

inline StreamId id() const

inline void *nativeHandle() const

## Stream Utilities

### Getting the Current CUDA Stream

To obtain the current `cudaStream_t` for use in CUDA kernels:

PyTorch version 2.13+

```
#include <torch/csrc/stable/accelerator.h>

// nativeHandle() requires PyTorch 2.13+
cudaStream_t stream = static_cast<cudaStream_t>(
 torch::stable::accelerator::getCurrentStream(tensor.get_device_index()).nativeHandle());

// Now you can use 'stream' in your CUDA kernel launches
my_kernel<<<blocks, threads, 0, stream>>>(args...);
```

PyTorch version 2.9-2.12

```
#include <torch/csrc/inductor/aoti_torch/c/shim.h>
#include <torch/headeronly/util/shim_utils.h>

// Use the ABI-stable C shim API to get the current CUDA stream.
void* stream_ptr = nullptr;
TORCH_ERROR_CODE_CHECK(
 aoti_torch_get_current_cuda_stream(tensor.get_device_index(), &stream_ptr));
cudaStream_t stream = static_cast<cudaStream_t>(stream_ptr);

// Now you can use 'stream' in your CUDA kernel launches
my_kernel<<<blocks, threads, 0, stream>>>(args...);
```

Note

When using C shim APIs, the `TORCH_ERROR_CODE_CHECK` macro is required to properly check error codes and throw appropriate exceptions. `nativeHandle()`, along with all our highlevel C++ utility APIs, does this check for you.

## CUDA BLAS Handle

void *torch::stable::accelerator::getCurrentCUDABlasHandle(bool setup = true)

Returns a borrowed BLAS handle for the current device. PyTorch owns the handle.
See `at::cuda::getCurrentCUDABlasHandle` for the behavior of `setup`.

Include `<torch/csrc/stable/accelerator.h>` and define `USE_CUDA` when compiling
the extension. This API requires PyTorch 2.16 or newer headers.

Targets from PyTorch 2.10 through 2.15 support `setup=true`. Passing
`setup=false` requires a PyTorch 2.16 or newer target. Targets of PyTorch 2.16
or newer also require a PyTorch 2.16 or newer runtime.

## CUDA Error Checking Macros

These macros provide stable ABI equivalents for CUDA error checking.
They wrap CUDA API calls and kernel launches, providing detailed error
messages using PyTorch's error formatting.

### STD_CUDA_CHECK

STD_CUDA_CHECK(EXPR)

Checks the result of a CUDA API call and throws an exception on error.
Users of this macro are expected to include `cuda_runtime.h`.

**Example:**

```
STD_CUDA_CHECK(cudaMalloc(&ptr, size));
STD_CUDA_CHECK(cudaMemcpy(dst, src, size, cudaMemcpyDeviceToHost));
```

Minimum compatible version: PyTorch 2.10.

```
### STD_CUDA_KERNEL_LAUNCH_CHECK

```{c:macro} STD_CUDA_KERNEL_LAUNCH_CHECK()

Checks for errors from the most recent CUDA kernel launch. Equivalent to
`STD_CUDA_CHECK(cudaGetLastError())`.

**Example:**

```cpp
my_kernel<<<blocks, threads, 0, stream>>>(args...);
STD_CUDA_KERNEL_LAUNCH_CHECK();
```

Minimum compatible version: PyTorch 2.10.

```
## Warning Macros

These macros are the stable ABI counterparts of `TORCH_WARN` and
`TORCH_WARN_ONCE`.

They differ from `TORCH_WARN` and `TORCH_WARN_ONCE` in two ways:

- Arguments are streamed through `std::ostringstream` rather than `c10::str`,
 so `std::optional`, scoped enums without an `operator<<`, and wide strings
 compile with `TORCH_WARN` but not with `STABLE_TORCH_WARN`.
- The warning is always a `UserWarning`. There is not yet a stable ABI
 equivalent of `TORCH_WARN_DEPRECATION`.

### STABLE_TORCH_WARN

```{c:macro} STABLE_TORCH_WARN(...)

Emits a warning with the given message.

**Example:**

```cpp
STABLE_TORCH_WARN("my_op got n=", n, ", which may be slow");
```

Minimum compatible version: PyTorch 2.9.
Build time minimum version: PyTorch 2.16.

```
### STABLE_TORCH_WARN_ONCE

```{c:macro} STABLE_TORCH_WARN_ONCE(...)

Emits a warning the first time the call site is reached, or on every call while
`torch.set_warn_always(True)` is in effect.

**Example:**

```cpp
STABLE_TORCH_WARN_ONCE("my_op is deprecated, use my_new_op instead");
```

Minimum compatible version: PyTorch 2.16.
Build time minimum version: PyTorch 2.16.

```
## Header-Only Utilities

The `torch::headeronly` namespace provides header-only versions of common
PyTorch types and utilities. These can be used without linking against libtorch
at all! This portability makes them ideal for maintaining binary compatibility
across PyTorch versions.

### Error Checking

`STD_TORCH_CHECK` is a header-only macro for runtime assertions:

```cpp
#include <torch/headeronly/util/Exception.h>

STD_TORCH_CHECK(condition, "Error message with ", variable, " interpolation");
```

Wherever you used `TORCH_CHECK` before, you can replace usage with `STD_TORCH_CHECK`
to remove the need to link against libtorch. The only difference is that when the
condition check fails, `TORCH_CHECK` throws a fancier `c10::Error` while
`STD_TORCH_CHECK` throws a `std::runtime_error`.

### Core Types

The following `c10::` types are available as header-only versions under
`torch::headeronly::`:

- `torch::headeronly::ScalarType` - Tensor data types (Float, Double, Int, etc.)
- `torch::headeronly::DeviceType` - Device types (CPU, CUDA, etc.)
- `torch::headeronly::MemoryFormat` - Memory layout formats (Contiguous, ChannelsLast, etc.)
- `torch::headeronly::Layout` - Tensor layouts (Strided, Sparse, etc.)

```
#include <torch/headeronly/core/ScalarType.h>
#include <torch/headeronly/core/DeviceType.h>
#include <torch/headeronly/core/MemoryFormat.h>
#include <torch/headeronly/core/Layout.h>

auto dtype = torch::headeronly::ScalarType::Float;
auto device_type = torch::headeronly::DeviceType::CUDA;
auto memory_format = torch::headeronly::MemoryFormat::Contiguous;
auto layout = torch::headeronly::Layout::Strided;
```

### Accumulate Types

`acc_type<T, is_cuda>` and `acc_type_device<T, DeviceType>` give the dtype a
reduction over `T` should accumulate into, using the same tables as `at::acc_type`:

```
#include <torch/headeronly/core/AccumulateType.h>

using acc_t = torch::headeronly::acc_type<torch::headeronly::Half, /*is_cuda*/true>;
```

### TensorAccessor

`TensorAccessor` provides efficient, bounds-checked access to tensor data.
You can construct one from a stable tensor's data pointer, sizes, and strides:

```
#include <torch/headeronly/core/TensorAccessor.h>

// Create a TensorAccessor for a 2D float tensor
auto sizes = tensor.sizes();
auto strides = tensor.strides();
torch::headeronly::TensorAccessor<float, 2> accessor(
 static_cast<float*>(tensor.mutable_data_ptr()),
 sizes.data(),
 strides.data());

// Access elements
float value = accessor[i][j];
```

### Dispatch Macros

Header-only dispatch macros (THO = Torch Header Only) are available for
dtype dispatching:

```
#include <torch/headeronly/core/Dispatch_v2.h>

THO_DISPATCH_V2(
 tensor.scalar_type(), // will be resolved as scalar_t
 "my_kernel",
 AT_WRAP(([&]() {
 // code to specialize with scalar_t
 // scalar_t is the resolved C++ type (e.g. float, double)
 auto* data = static_cast<scalar_t*>(tensor.mutable_data_ptr());
 Scalar s(*data);
 })),
 AT_EXPAND(AT_ALL_TYPES),
 AT_EXPAND(AT_COMPLEX_TYPES),
 torch::headeronly::ScalarType::Half,
 // as many type arguments as needed
);
```

`THO_DISPATCH_V2` works the same way as `AT_DISPATCH_V2` (see
`ATen/Dispatch_v2.h`) but does not require linking against libtorch.
As a result, whereas `AT_DISPATCH_V2` would have thrown `c10::NotImplementedError`
for unimplemented paths, `THO_DISPATCH_V2` will throw `std::runtime_error`.

For ease of use, we've also migrated the below AT_* macros representing
collections of types to be header-only and thus have no dependency on libtorch:

- `AT_FLOATING_TYPES`
- `AT_INTEGRAL_TYPES`
- `AT_INTEGRAL_TYPES_V2`
- `AT_ALL_TYPES`
- `AT_COMPLEX_TYPES`
- `AT_ALL_TYPES_AND_COMPLEX`
- `AT_FLOAT8_TYPES`
- `AT_BAREBONES_UNSIGNED_TYPES`
- `AT_QINT_TYPES`

If your extension uses our older AT_DISPATCH version 1 infrastructure,
you can also migrate to a header-only libtorch-free world without upgrading
everything to version 2.

`THO_DISPATCH_SWITCH` and `THO_DISPATCH_CASE` are the header-only
equivalents of `AT_DISPATCH_SWITCH` and `AT_DISPATCH_CASE`. Similarly,
the only user-visible difference is the exception type on an unhandled dtype,
where the `AT_` version throws a `c10::NotImplementedError` and the `THO_`
version throws a `std::runtime_error`.

The migration is pretty mechanical:

- `AT_DISPATCH_SWITCH` → `THO_DISPATCH_SWITCH`
- `AT_DISPATCH_CASE` → `THO_DISPATCH_CASE`
- `AT_PRIVATE_CASE_TYPE_USING_HINT` → `THO_PRIVATE_CASE_TYPE_USING_HINT`
- `at::ScalarType::X` → `torch::headeronly::ScalarType::X`

```
// ---- Before (requires linking against libtorch) ----
#include <torch/all.h>

#define MY_DISPATCH_CASE_FLOATING_TYPES(...) \
 AT_DISPATCH_CASE(at::ScalarType::Float, __VA_ARGS__) \
 AT_DISPATCH_CASE(at::ScalarType::Half, __VA_ARGS__) \
 AT_DISPATCH_CASE(at::ScalarType::BFloat16, __VA_ARGS__)

#define MY_DISPATCH_FLOATING_TYPES(TYPE, NAME, ...) \
 AT_DISPATCH_SWITCH(TYPE, NAME, \
 MY_DISPATCH_CASE_FLOATING_TYPES(__VA_ARGS__))
```

```
// ---- After (header-only, no libtorch dependency) ----
#include <torch/headeronly/core/Dispatch.h>

#define MY_DISPATCH_CASE_FLOATING_TYPES(...) \
 THO_DISPATCH_CASE(torch::headeronly::ScalarType::Float, __VA_ARGS__) \
 THO_DISPATCH_CASE(torch::headeronly::ScalarType::Half, __VA_ARGS__) \
 THO_DISPATCH_CASE(torch::headeronly::ScalarType::BFloat16, __VA_ARGS__)

#define MY_DISPATCH_FLOATING_TYPES(TYPE, NAME, ...) \
 THO_DISPATCH_SWITCH(TYPE, NAME, \
 MY_DISPATCH_CASE_FLOATING_TYPES(__VA_ARGS__))
```

For the complete list of header-only APIs, see `torch/header_only_apis.txt`
in the PyTorch source tree.

## Parallelization Utilities

template<class F>
inline void torch::stable::parallel_for(const int64_t begin, const int64_t end, const int64_t grain_size, const F &f)

Stable parallel_for utility.

Provides a stable interface to at::parallel_for for parallel execution. The function f will be called with (begin, end) ranges to process in parallel. grain_size controls the minimum work size per thread for efficient parallelization.

Minimum compatible version: PyTorch 2.10.

Template Parameters:

**F** - The callable type

Parameters:

- **begin** - The start of the iteration range.
- **end** - The end of the iteration range (exclusive).
- **grain_size** - The minimum number of iterations per thread.
- **f** - The function to execute in parallel.

inline uint32_t torch::stable::get_num_threads()

Gets the number of threads for the parallel backend.

Provides a stable interface to at::get_num_threads.

Minimum compatible version: PyTorch 2.10.

Returns:

The number of threads

## CPU Capability Queries

template<typename T>
inline std::optional<T> torch::stable::cpu::get_cpu_capability(const char *key)

Looks up a key in the CPU capabilities reported by at::cpu::get_cpu_capabilities().

The runtime snapshots the ATen map on first lookup and exposes individual values by NUL-terminated key, keeping the map and IValue types behind the ABI.

T must be int64_t, bool, or std::string. A missing key returns std::nullopt. A key with a different value type raises an error.

Minimum compatible version: PyTorch 2.16. Build time minimum version: PyTorch 2.16.