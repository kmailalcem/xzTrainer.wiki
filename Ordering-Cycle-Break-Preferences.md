### The cycles break at the absolute most horrible spot. 
Tap on the "+" icon in the timer screen, and tap the gear icon. 
This will take you to a page where you can select which styles you would like to have the cycles broken.

<img src="https://github.com/kmailalcem/xzTrainer/blob/master/screenshots/memo_generation.png" height=500>


### How do I know what those styles do?
Tap on the style you are interested in looking. 
This will take you to a page with descriptions at the top describing what this option does. 
The bottom of the page will tell you exactly what this option does.

<img src="https://github.com/kmailalcem/xzTrainer/blob/master/screenshots/description.png" height=500> <img src="https://github.com/kmailalcem/xzTrainer/blob/master/screenshots/description2.png" height=500>

### How do I interpret this table?
The first column means where the letter pair starts (e.g. C), and the second column is the pieces that are promoted and considered first when the previous cycle ended with C. "First" means we are looking at the beginning of a letter pair.

If the method name starts with "avoids", the list of pieces are shown in red and are considered last.

### I want one of the options to take effect before all others.
You may alter the priority (0-100) in the description page of the option. 
The higher the priority, the earlier the pieces listed are considered in a "preferring" method, and the later the pieces listed are considered in an "avoiding" method.

### I turned on a million options. How do I know exactly which pieces will be given how much priority?
Scroll down to the bottom of the page, and tap "Order Priority Myself". You will see a detailed list of which pieces come before or after which piece, given each and every spot where the letter pair starts.

<img src="https://github.com/kmailalcem/xzTrainer/blob/master/screenshots/priorities.png" height=500>

### I don't use any of these methods.
We are looking to expand the library of methods too.
If you use other methods for blindfolded solving and hope that xzTrainer support them, you can raise an issue on GitHub requesting it to be added.
Please provide a brief summary of how the method works, which buffer pieces are required, and what makes a comfortable and/or uncomfortable cycle break.

3-style users: Please see [the main page](https://github.com/kmailalcem/xzTrainer#a-note-on-3-style) for more info.

### I really hope that X is taken as a target before Y.
You can customize the order in the "Order Priority Myself" page and turn on "Apply".
This will allow you to go into each point of cycle break and customize your own order.

<img src="https://github.com/kmailalcem/xzTrainer/blob/master/screenshots/reorder_priority.png" height=500>

This list is central to memo generation, so while a custom order is applied, you won't be able to switch buffers.
You also wouldn't be able to enable or disable any memo options.

It's okay to temporarily disable "Apply". Your previous order will be saved even if you turned on other options.
If you wish to update your ordering to the one determined by the options you turned on, tap "Reset".