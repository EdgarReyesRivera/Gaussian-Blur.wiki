# FPGA-Based Gaussian Blur Image Processing Implementation

## Overview
This project implements a real-time Gaussian blur filter on a Cyclone V SoC FPGA using Verilog. The system takes a 160x120 image (stored in .mif format), processes it through a 3x3 Gaussian kernel, and displays the blurred result on a VGA display. The implementation leverages efficient memory management and parallel processing capabilities of the FPGA to achieve real-time image processing.

## Background

### Input Image Processing
The system works with a 160x120 resolution image which is:
1. Converted to a Memory Initialization File (.mif) format
2. Loaded into the FPGA's memory during programming
3. Processed through the Gaussian blur filter
4. Scaled up for 640x480 VGA display output

### Gaussian Blur
Gaussian blur is a widely used image processing technique that reduces image noise and detail using a Gaussian kernel. Our implementation uses a 3x3 kernel with the following weights:
```
| 1 2 1 |
| 2 4 2 | / 16
| 1 2 1 |
```

The blur process:
1. Each pixel is processed using its 8 surrounding neighbors
2. Center pixel has highest weight (4/16 = 25%)
3. Adjacent pixels (top, right, bottom, left) have medium weight (2/16 = 12.5%)
4. Corner pixels have lowest weight (1/16 = 6.25%)
5. All weights sum to 1 (16/16) to maintain image brightness

## Hardware Details

### FPGA Platform
- Board: Cyclone V SoC (5CSEMA5F31C6)
- Memory: On-chip memory blocks
- Display: VGA output (640x480 @ 60Hz)
- Input Controls: 
  - KEY[0]: Reset/Display Image
  - KEY[1]: Start Blur Processing

### Memory Management
- Base image stored in .mif format (160x120)
- Color depth: 24-bit RGB (8 bits per channel)
- Double buffering for smooth display updates
- Memory-efficient processing using fixed-point arithmetic

### Running the Program
1. **Initial State**
   - Upon programming, the FPGA will display the original unprocessed image

2. **Processing the Image**
   - Press KEY[1] to start the Gaussian blur calculation
   - The system will process the entire image
   - Processing takes approximately 16ms

3. **Displaying the Image**
   - Press KEY[0] to display the blurred image

4. **Continual Blurring**
   - If you would like to continue blurring the image continue by pressing KEY[1] followed by KEY[0] until satisfied

## File Structure and Purpose

### Core Components

1. `vga_frame.v`
   - Purpose: Frame buffer memory implementation
   - Key features:
     - Uses Altera's RAM IP core
     - Dual-port access for simultaneous read/write
     - Stores image data with 24-bit color depth
   - Why it's needed: Provides essential image data storage

2. `vga_driver.v`
   - Purpose: VGA display controller
   - Key features:
     - Generates VGA timing signals (hsync/vsync)
     - Controls pixel clock
     - Manages 640x480@60Hz display timing
     - Handles scaling from 160x120 to 640x480
   - Why it's needed: Controls VGA monitor output and timing

3. `gaussian_processor.v`
   - Purpose: Gaussian blur implementation
   - Key features:
     - Implements 3x3 sliding window
     - Performs weighted average calculations
     - State machine for pixel processing
     - Real-time blur computation
   - Why it's needed: Core image processing functionality

4. `gaussian_blur_top.v`
   - Purpose: System controller
   - Key features:
     - Coordinates all system modules
     - Manages user input handling
     - Controls memory addressing
     - Orchestrates processing flow
   - Why it's needed: Main system controller and coordinator

5. `debounce.v`
   - Purpose: Input signal conditioning
   - Key features:
     - Debounces physical button inputs
     - Provides clean control signals
   - Why it's needed: Ensures reliable user input processing

### Supporting Files
- `image.mif`: Contains source image data

## Detailed Implementation

### Gaussian Blur Process
The blur implementation follows these steps:

1. Pixel Window Selection:
```verilog
case (pixel_count)
    0: process_address <= calc_address(x_pos-1, y_pos-1);
    1: process_address <= calc_address(x_pos, y_pos-1);
    2: process_address <= calc_address(x_pos+1, y_pos-1);
    // ... and so on for all 9 pixels
endcase
```

2. Color Channel Processing:
```verilog
// Center pixel
r_sum = window[4][23:16] * CENTER_WEIGHT;
g_sum = window[4][15:8] * CENTER_WEIGHT;
b_sum = window[4][7:0] * CENTER_WEIGHT;

// Adjacent pixels
r_sum = r_sum + (window[1][23:16] + window[3][23:16] + 
                 window[5][23:16] + window[7][23:16]) * ADJACENT_WEIGHT;
// ... similar for g_sum and b_sum

// Corner pixels
r_sum = r_sum + (window[0][23:16] + window[2][23:16] + 
                 window[6][23:16] + window[8][23:16]) * CORNER_WEIGHT;
// ... similar for g_sum and b_sum
```

3. Final Pixel Calculation:
```verilog
processed_data <= {
    (r_sum/TOTAL_WEIGHT),
    (g_sum/TOTAL_WEIGHT),
    (b_sum/TOTAL_WEIGHT)
};
```

### Display Scaling
- Input/Processing Resolution: 160x120
- Display Resolution: 640x480
- Each processed pixel is expanded 4x in both dimensions for display
- Scaling handled during VGA output phase

## Results

### Performance Characteristics
- Processing latency: ~16ms per frame
- Memory usage: 
  - Frame buffers: 160x120x24 bits x 2
  - Total memory requirement: ~115KB

### Development Progression
The implementation went through several stages, documented in the attached images:
1. This is the initial image without any blurring
![image](https://github.com/user-attachments/assets/6275b0ad-1d2b-4039-aa17-26f357e2ef85)

2. Initial pattern test showing diagonal lines 
![20241211_193329](https://github.com/user-attachments/assets/c2032121-b9cd-432d-aecc-e8bb5ae08cb2)

3. Early version with visible banding artifacts
![image](https://github.com/user-attachments/assets/2891692c-da81-4300-ba12-f2157bae7099)

4. Intermediate stage with weird display issues of repeating patterns
![20241212_195855](https://github.com/user-attachments/assets/e9a378c6-3e75-4a2c-94eb-b3f0542889fb)

5. Improved by getting rid of the repeating patterns, but converted the image to be mostly green and blue
![20241212_202445](https://github.com/user-attachments/assets/a409f06b-f4a4-49af-b1e5-16599e401dd4)

6. Final version with correct blur effect
![image](https://github.com/user-attachments/assets/2b587761-de5c-4ba1-acc1-cdd3f00c37a7)

## Conclusion
The project successfully implements real-time Gaussian blur processing on FPGA hardware. Key achievements include:
- Efficient memory utilization
- Real-time processing capability
- Stable VGA output
- Effective blur implementation

The system provides a foundation for more complex image processing operations and can be extended to support additional features or effects.

## Future Improvements
Potential enhancements include:
- Configurable kernel sizes
- Multiple blur passes
- Additional image processing effects
- User-adjustable blur intensity

## Citations and References
1. VGA Driver base implementation adapted from:
   - https://projectf.io/posts/fpga-graphics/
2. Memory management techniques inspired by:
   - https://github.com/alecamaracm/Verilog-Game-Engine-with-PowerPoint-designer/wiki

## Project Files
- `vga_frame.v`: Frame buffer implementation
- `vga_driver.v`: VGA signal generation
- `gaussian_processor.v`: Blur implementation
- `gaussian_blur_top.v`: System controller
- `debounce.v`: Input debouncing
- `image.mif`: Source image data


https://github.com/user-attachments/assets/03598cc5-f83d-495e-8dec-2e3497302ec7

