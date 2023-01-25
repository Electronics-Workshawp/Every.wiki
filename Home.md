The Every library allows you to create a timer/scheduler for the Arduino platform. It allows you to trigger an action or function after a specific interval of time has passed. This is useful for scheduling tasks or creating timed events in an Arduino sketch.

This library is an implementation of a timer/scheduler for the Arduino platform. It allows you to create an object that can trigger an action after a specific interval of time has passed. The class includes the following features:

The constructor, Every(unsigned long interval, char* unit), takes in an interval and a unit of time (microseconds, milliseconds, seconds, or minutes) and initializes the timer.

The update() method should be called in the loop() function of the sketch to check if the interval has passed and trigger the action if necessary.

The trigger() method should be called to check if the action should be triggered. It returns true if the interval has passed and the action should be triggered, and false otherwise.

The pause() and resume() methods allow you to pause and resume the timer.

The remaining() method returns the amount of time remaining until the next trigger.

The setInterval(float interval,char* unit) method allows you to change the interval after the object is created.

The setRepeat(bool repeat) method allows you to specify if the timer should trigger only once or repeat.

The setCallback(void (*callback)()) method allows you to specify a callback function that will be called when the interval has passed.

This class can be useful for scheduling tasks or creating timed events in an Arduino sketch.


