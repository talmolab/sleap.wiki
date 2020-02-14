# CudNN initialization error

Some users get an error when they try to train or run inference using a GPU. The error looks something like this:

```
2020-02-10 13:33:07.127692: E tensorflow/stream_executor/cuda/cuda_dnn.cc:329] Could not create cudnn handle: CUDNN_STATUS_INTERNAL_ERROR
2020-02-10 13:33:07.150804: E tensorflow/stream_executor/cuda/cuda_dnn.cc:329] Could not create cudnn handle: CUDNN_STATUS_INTERNAL_ERROR
2020-02-10 13:33:07.151045: W tensorflow/core/common_runtime/base_collective_executor.cc:216] BaseCollectiveExecutor::StartAbort Unknown: Failed to get convolution algorithm. This is probably because cuDNN failed to initialize, so try looking to see if a warning log message was printed above.
```

If you get this error, try running this line before you start SLEAP:

```export TF_FORCE_GPU_ALLOW_GROWTH=true```

(You'll need to run this line every time you open your terminal to run SLEAP; in the future we should probably have SLEAP automatically set this environment variable when needed.)

# Alt-clicking

By default, Ubuntu 16 preempts Alt-Drag for moving windows, so it doesn't work for zooming/moving instances. Here's how to disable this behavior so that you can use alt-clicking and alt-dragging in SLEAP:

1. Install the configuration app by running 

```sudo apt-get install compiz-plugins```

2. Open the configuration app to the relevant page by running

```ccsm -p move```

3. Change the key to initiate window move with the mouse from `Alt` to `Super` (or another combination of keys if you prefer). Note that unchecking "Enabled" does not work; you must change the key from `Alt` to something else.