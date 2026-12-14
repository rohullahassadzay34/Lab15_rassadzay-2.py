"""
Program Name: Plotting Cubic Numbers
Author: Rohullah Assadzay
Purpose: Generate and visualize the first 5 and first 5000
         cubic numbers using Matplotlib and save both plots
         as separate PNG files.
"""

import matplotlib.pyplot as plt


# Part 1: Manually generate the first 5 cubic numbers.
input = [1, 2, 3, 4, 5]
output = [1, 8, 27, 64, 125]

# Create and customize the first plot.
fig1, ax1 = plt.subplots()
ax1.plot(input, output)
ax1.set_title("First 5 Cubes")
ax1.set_xlabel("Value")
ax1.set_ylabel("Cube of Value")

# Save the first plot as a PNG file.
fig1.savefig("cubes_5.png")


# Part 2: Automatically generate the first 5000 cubic numbers.
input2 = [x for x in range(1, 5001)]
output2 = [x * x * x for x in input2]

# Create and customize the second plot.
fig2, ax2 = plt.subplots()
ax2.plot(input2, output2)
ax2.set_title("First 5000 Cubes")
ax2.set_xlabel("Value")
ax2.set_ylabel("Cube of Value")

# Save the second plot as a PNG file.
fig2.savefig("cubes_5000.png")