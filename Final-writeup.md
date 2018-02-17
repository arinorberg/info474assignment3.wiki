## Data Description + Visualization Storyboards

[link to data description and visualization storyboards](https://github.com/arinorberg/info474assignment3/wiki/Data-domain-and-interface-storyboard)

## A brief description of your final interactive visualization application.

We created an interactive scatterplot, that takes in the Boston dataset and allows a customized display of data. The x-axis and y-axis variables can be chosen from a dropdown menu, with the option to select any of the variables in the dataset. There is also a third dropdown menu to select a variable for color encoding. Each new selection will reconfigure the graph. We also included a 'Flip Axis' button for a simple one-click reconfiguration between the x and y variables. The range of values for both the x and y axes can be filtered using a slider with max handle. Through this direct manipulation the user can dynamically query the data to only include those they want to focus on. Lastly, we included a tooltip for data-on-demand. When hovering over a data point the current x, y and color variable name and value are shown. 

## An explanation of changes between the storyboard and the final implementation.

For the most part, we were able to implement all of the various filter features that we had storyboarded prior to building. 
We did want to have a range slider in which both min and max criteria could be chosen, but ended up only being able to implement a slider with max handle.

### [Bundled source code](https://github.com/arinorberg/info474assignment3)

### Breakdown for how work was split:

#### Ari: Was able to focus on the styling aspects and implementing the filter features.
#### Jill: Was able to focus on the dropdown and button feature.
However, almost all of the building of the visualization and each of interactions was done together through a collaborative coding space. We peer-programmed together to cross-check and optimize our project's features. Ultimately, we both helped each other and each contributed to every aspect of the project collaboratively.

## Commentary on the development process
#### Roughly how much time did you spend developing your application? 
~21 hours

#### What aspects took the most time?
There was a learning curve in figuring out how to use D3, in which we had to do a lot of research and testing. Just being able to create a slider or a dropdown or a button created some roadblocks. Also, getting their functionalities to work was sometimes challenging. Such as having the button reconfigure the graph. The nature of our interactions caused us to keep track of a lot of variables, so whenever there was an interaction, updating the variables often became complicated. This caused a few strange bugs that were hard to identify, and so debugging was also time-consuming. 