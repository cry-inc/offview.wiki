We use Doxygen to produce our code documentation. That means we have to use a special comment style which can be translated by Doxygen into a nice HTML page.

## How to create the code documentation

Copy the Doxygen binary into the project folder or to a different location and add its folder to the PATH variable of your system. (Or just use the installation tool for your OS like apt or aptitude for Debian and Ubuntu.)

Then start a new terminal and change the dir to the OffView project folder. Then type "doxygen Doxyfile". The Doxyfile is supplied with the code, in this file are the settings for Doxygen stored. After Doxygen has finished you can find the code documentation under doc/code/index.html

## Wrinting comments for Doxygen

In all header files we describe only the classes and object variables, NOT the methods. Object variables do not always need a detailed description, in most cases the brief description is enough:

	/**
	 * @class MyClass
	 * @brief A very short description of the class
	 *
	 * This is the full description with a long text over a few lines!
	 *
	 * @see AbstractBaseClass
	 * @author Jimmy Wurzel
	 * @date 2010-01-31
	 */

	/**
	 * @brief The optional polygon color
	 */
	QColor objectColor;

	/**
	 * @brief Another object var
	 * 
	 * This seems to be a more complicated one, so it will
	 * probably need a longer and more detailed description!
	 */
	IScene *scene;

In all cpp files we delegate to the class description and describe only the methods, NOT the classes itself:

	/**
	 * @file MyClass.cpp
	 * @see MyClass
	 * @author Jimmy Wurzel
	 * @date 2010-01-31
	 */

	/**
	 * @brief Optional short description of the function
	 *
	 * This is the normal and longer description of the function!
	 *
	 * @param [in]  a Integer input value
	 * @param [out] b Float output with the value a+3.3
	 *
	 * @return Returns a*3.3
	 */
	double blabla(int a, float *b)
	{
	  *b = a + 3.3;
	  return a * 3.3;
	}

Please see [here](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) for a better explanation. 