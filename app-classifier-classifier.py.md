* Implementation of tool for learning and classifying drawn symbols. 

* Tool can be used in the learning mode. In that case, t waits for user to
  draw given number of symbol versions, and then runs the learning. 

* Tool can be used in the classifying-mode. In this case, it gives 
  a possibility to compare the symbol drawn by user with the learned symbol.

* For now, there is only the possibility of comparing to exactly one symbol.
  It can be both hard-coded letter "k" (running app with -s) 
  and the user-made own symbol that can be provided in the learning mode.  

* For learning and similarity measuring we use scikit-learn library,
  specifically the nearest neighbour methods.
  