`#include <Every.h>`
`Every everySecond(1, "seconds");`

`void setup() {`
  `pinMode(LED_BUILTIN, OUTPUT);`
`}`

`void loop() {`
  `everySecond.update();`
  `if (everySecond.triggered()) {`
    `digitalWrite(LED_BUILTIN, !digitalRead(LED_BUILTIN));`
  `}`
`}`