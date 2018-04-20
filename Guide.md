The "discrete_planner" module
-------------------------------------
The discrete planners in the ``discrete_planner`` module can be used to search for a discrete path between the start and end positions of a holonomic robot in a static, 2D environment.

Executing a Planner
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Define your robot and its environment the following way:

**world_state**
	A non-empty, 2D list that represents an environment with 0 indicating a navigable state and 1 indicating an occupied/obstacle state.

**robot_pose**
	An (x,y) tuple that represents the robot's initial position in the world_state. 
		
		*robot_pose must be within the limits of the world state and not be in an occupied/obstacle state*

**goal_pose**
	An (x,y) tuple that represents the robot's final goal position in the world_state.

		*goal_pose must be within the limits of the world state and not be in an occupied/obstacle state*

The user executes any planner by calling the ``search()`` method with information about the robot’s environment in the arguments::

	search(world_pose, robot_pose, goal_pose)

The search method can return either ``None`` or a list containing (x,y) tuples that describe a discrete path between the **robot_pose** and the **goal_pose**.

If the ``search()`` method returns a path, the ``plot_path()`` method will plot this path in the environment::

	plot_path(path)

Discrete Planners
~~~~~~~~~~~~~~~~~~~~~~~~~~~
The ``DiscretePlanner`` class is a parent class of the ``RandomPlanner`` and ``OptimalPlanner`` classes. Going forward, the ``DiscretePlanner`` class could be easily expanded to incorporate more discrete planners, such as probabilistic road map (PRM) and randomly exploring random trees (RRT) planners.

Random Planner
+++++++++++++++
In the ``RandomPlanner`` class, the robot moves randomly from the **robot_pose** until it either finds the **goal_pose** or the **max_step_number** is reached: 

**max_step_number**
	A positive integer (int>=0) that determines the maximum number of steps the random planner can take to find the goal pose.

Each next step is random, but the robot will only consider orthogonal, feasible spaces (no occupied/obstacle spaces or spaces outside the **world_state** limits). Additionally, due to the robot's limited memory, the robot will not visit a space that has been visited in the last sqrt(**max_step_number**) steps, unless it's the only option.

A* Search in the Optimal Planner
++++++++++++++++++++++++++++++++++
The ``OptimalPlanner`` class executes an A* search, which finds the shortest distance by comparing the total cost of reaching points through their neighbors. The marginal cost of reaching a point through its neighbor is the cost of moving one orthogonal unit (distance of 1) plus the heuristic function. The heuristic function is key to determining how A* is executed. Because we are operating with a square grid where only orthogonal moves are allowed, I chose to use the Manhattan distance as my heuristic function: ::

	h(point) = abs(point_x - goal_x) + abs(point_y - goal_y)

The advantages of A* search include that it's a complete search and will return the shortest path if a path exists. The disadvantage is that its implementation is more complex than that of a random search. 

Comparison of the Two Planners
+++++++++++++++++++++++++++++++++++
If a path exists, the ``OptimalPlanner`` ``search()`` method will return the shortest path while the ``RandomPlanner`` ``search()`` will return either a feasible path or ``None``. If a path does not exist, both ``search()`` methods will return ``None``. Because the optimal planner is a complete search, ``None`` will indicate that no feasible path exists. However, in random planner, ``None`` can only represent that a path was not found when the **max_step_number** was reached. Thus, the ``OptiamlPlanner`` outperforms the ``RandomPlanner``. 