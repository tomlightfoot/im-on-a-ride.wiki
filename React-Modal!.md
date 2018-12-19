![](https://i1244.photobucket.com/albums/gg576/sacullezzar/Screen%20Shot%202018-12-19%20at%2012.11.22_zpsslqjbx3b.png)

The modal which appears when clicking on a ride is a component rendered to the page and populated by data from the database in each case.

With the data stored in the 'state' for the map page, the information is passed to the Modal component via 'props', or properties.

![](http://i1244.photobucket.com/albums/gg576/sacullezzar/Screen%20Shot%202018-12-19%20at%2011.49.35_zpsm4mohfow.png)
This screenshot shows the function used to load database information into the state (`componentDidMount`), and the function used when each individual ride is clicked (`toggleRideInfo`).  The 'ride' argument passed to this is the name of the clicked ride, shown below:

![](http://i1244.photobucket.com/albums/gg576/sacullezzar/Screen%20Shot%202018-12-19%20at%2011.50.11_zpspzshouzg.png)

![](http://i1244.photobucket.com/albums/gg576/sacullezzar/Screen%20Shot%202018-12-19%20at%2011.51.52_zpsvjt8goqd.png)
This is the conditional which requires both the 'showModal' (also stored in the state for the map component), and the 'InfoBox' itself to be true.  'showModal' is toggled between true and false using the `handleTogglemodal` (shown below) function which is called within `toggleRideInfo`)

![](https://i1244.photobucket.com/albums/gg576/sacullezzar/Screen%20Shot%202018-12-19%20at%2012.19.14_zpsiiq4jkue.png)

![](http://i1244.photobucket.com/albums/gg576/sacullezzar/Screen%20Shot%202018-12-19%20at%2011.53.03_zpsurm5bzzh.png)
This is the JSX which pulls in the data as props.  The data is in JSON format, so we can simply specify the parameter required for each use.

