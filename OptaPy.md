With OptaPy, Python developers can now solve AI planning problems such as 
* the vehicle routing problem and 
* employee rostering . 

Let me show you how to use OptaPy and a bit of plain Python code to tackle a typical mathematical optimization problem: 
* generate a better school timetable schedule for teachers and students. 

About OptaPy :
* OptaPy is an open source project. 
* It’s available in PyPI and is usable from a normal Python installation. 
* Internally, OptaPy uses OptaPlanner, so it does need a JDK installed. 
* Currently, it’s significantly slower than using OptaPlanner directly from Java (or Kotlin for that matter), but it works and we’re investigating ways to bridge the performance gap. 
* Let’s optimize that school timetable in pure Python. 

# Ref
* https://www.optaplanner.org/blog/2021/10/05/ANewAIConstraintSolverForPythonOptaPy.html