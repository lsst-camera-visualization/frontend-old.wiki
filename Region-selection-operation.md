Currently there will be three ways to specify the region

1. to create a rectangle box, specify the region with 4 coordinate `<command> (<top>, <left>, <bottom>, <right>)` as the parameter to command line.

2. to create a rectangle region, use `<command> rect <viewer id>` as the region command. It will then wait for the user to draw a rectangle region on the viewer.

3. to create a circle region, use `<command> circle <viewer id> radius=<radius>` as the region command. It will the wait for the user to specify the center on the viewer.

4. we could define a region by name using the methods mentioned above `region <region name> = <selection methods>`. And use the name as reference for the later operation.
