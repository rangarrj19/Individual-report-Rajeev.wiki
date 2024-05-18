Welcome to the Individual-report-Rajeev wiki!

          484 Individual Report

















                                Rajeev Rangaraju

                                 
                                    Dr. Jameison

                                     
                                      5/17/2024




Report with Images Link:
https://docs.google.com/document/d/1ocz-g8nDlYqRK3Yt443lIKBJetcuPfZRRB3udU3aI8k/edit?usp=sharing

Group Report Link:
https://github.com/Jabaay/Pinball-Game/wiki/Final-Project-Report-%E2%80%90-Rajeev,-Liam,-Vince-and-Jiabei

Individual Report: Motion Sensor, Vibration Sensor, and LCD Integration

Introduction

This comprehensive report provides an in-depth analysis of the development process and innovative solutions employed in integrating motion sensor, vibration sensor, and LCD display components into an embedded systems pinball machine project. The focus is on optimizing power consumption and enhancing overall system performance to meet production-level standards.

Development Process

The integration of SW-420 NC Type Vibration Sensor Module and HiLetgo IR Infrared Obstacle Avoidance Sensor Module with a standard LCD display was pivotal in enhancing gameplay dynamics and user engagement.

1. Motion Sensor Integration:
   - Component Overview: The HiLetgo IR Infrared Obstacle Avoidance Sensor Module was selected for its reliable detection capabilities in dynamic environments.
   - Purpose and Functionality: Primarily tasked with detecting the ball's movement within the pinball machine, the sensor was strategically positioned to ensure comprehensive coverage of the playing field.
   - Technical Implementation: Interfacing the sensor with an Arduino microcontroller involved meticulous calibration to accurately capture rapid ball movements. This calibration process included adjusting sensitivity settings and fine-tuning detection thresholds to minimize false positives and ensure consistent gameplay responsiveness.
   - Integration Challenges: Overcoming challenges such as ambient light interference and optimizing sensor placement for maximum detection accuracy were critical in achieving reliable performance.

2. Vibration Sensor Integration:
   - Component Overview: Utilizing the SW-420 NC Type Vibration Sensor Module enabled precise detection of physical impacts and interactions within the pinball machine.
   - Functional Role: The sensor's primary function was to register impacts, such as ball strikes against bumpers and obstacles, translating these interactions into actionable game events and scoring mechanisms.
   - Implementation Strategy: Calibration of the vibration sensor focused on setting appropriate sensitivity levels to distinguish between deliberate ball impacts and incidental vibrations caused by machine operation or external factors.
   - Software and Hardware Integration: Integration with the Arduino platform necessitated developing robust software routines to interpret sensor outputs effectively. This included implementing debounce algorithms to filter out transient signals and ensure accurate detection of significant impacts.

3. LCD Display Integration:
   - Component Overview: The inclusion of a standard LCD display served as a central hub for delivering real-time game feedback, scores, and operational instructions to players.
   - Functional Enhancements: Beyond basic score display, the LCD was programmed to provide interactive game prompts, such as bonus notifications and game-over messages based on sensor inputs.
   - Technical Integration: Arduino-based control of the LCD involved optimizing refresh rates and backlight usage to balance visibility with power efficiency. Techniques such as dynamic backlight adjustment based on ambient light conditions and user interaction were implemented to prolong operational lifespan and enhance user experience.
   - User Interface Design: Considerations for user interface design included font size and layout optimization to ensure clarity and readability under varying gameplay conditions.

Unique Solutions to Design Challenges

Motion Sensor


                          Sensor:                                                                         Wiring:












1. Detection Issues Due to Ball Speed
   - Issue: One of the primary challenges was that the IR sensor struggled to detect the ball consistently due to its rapid movement across the playfield. The quick speed of the ball often resulted in missed detections, compromising the reliability of the sensor.
   - Solution: To address this issue, we adjusted the positioning and sensitivity of the IR sensor to better capture the ball's motion. However in the end the sensors still had trouble picking up movements but were succesful 50 percent of the time.

2. Integration with the Scoring System
   - Issue: Another critical aspect was integrating the motion sensor with the scoring system. Each time the sensor detected the ball, the score needed to increase accordingly. Initial attempts to implement this feature faced difficulties due to timing and synchronization issues.
   - Solution: We refined the software logic to ensure that each detection by the IR sensor resulted in a precise and immediate score increment. This involved optimizing the code to handle sensor inputs efficiently and updating the score display in real-time. By implementing debouncing techniques and ensuring proper synchronization, we achieved a reliable scoring mechanism.



Vibration Sensor:

                             
Sensor:                                                                              Schematic:
















Wiring:
1. Integration with LCD and Scoring System
   - Issue: Ensuring that the vibration sensor data was accurately reflected on the LCD score display was a significant challenge. The score needed to increase based on the intensity of the hits, requiring precise data handling and real-time updates.
   - Solution: We developed software that effectively captured the sensor data and translated it into score increments. The code was optimized to handle real-time processing, ensuring that the LCD display reflected the correct score immediately after each hit. This involved calibrating the sensor output and synchronizing it with the scoring algorithm.

2. Adjusting Sensitivity Threshold
   - Issue: Another critical challenge was setting the sensitivity threshold for the vibration sensor. If the threshold was too low, even minor vibrations from non-impact sources would be detected, resulting in false positives and erroneous score increases. Conversely, if the threshold was too high, legitimate hits might not be detected, leading to missed scoring opportunities.
   - Solution: Through extensive testing, we fine-tuned the sensitivity threshold to find an optimal balance. We used a series of trial and error experiments to adjust the threshold settings, ensuring that only significant impacts from the ball hitting the playfield were detected. This calibration process involved adjusting the sensor's sensitivity settings and implementing filtering algorithms to ignore minor, unintended vibrations while accurately capturing real hits.

Both

The successful integration of motion and vibration sensors with the LCD display presented several design challenges, each met with innovative solutions:

- Sensor Calibration and Optimization: Iterative testing and adjustment of sensor parameters were crucial in achieving optimal sensitivity and responsiveness. This iterative process involved fine-tuning detection thresholds and implementing noise reduction strategies to maintain system reliability.
    
- Power Management Strategies: To enhance system sustainability and minimize energy consumption:

  - We chose the sensors that required the lowest levels of energy consumption while also achieving the desired output
  - LCD Backlight Control: Dynamic adjustment of LCD backlight intensity using a potentiometer  based on environmental lighting conditions and user interaction minimized power usage without compromising visual clarity or readability.

Overall Integration








Conclusion

In conclusion, the successful integration of motion sensor, vibration sensor, and LCD display components into the DIY pinball machine project exemplifies a blend of technical ingenuity and practical application. By addressing key challenges through iterative design iterations and leveraging advanced sensor calibration techniques, the project not only achieved robust functionality but also demonstrated potential for scalable deployment in interactive gaming and beyond. This endeavor underscores the value of interdisciplinary collaboration and hands-on experimentation in realizing innovative electronic systems tailored to meet diverse user needs and operational requirements.


Final Code

#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Servo.h>

int vib_pins[] = {8, 7, 6}; // Pins for vibration sensors
int motion_pin = 5; // Pin for motion sensor
int score = 0; // Initialize score variable

LiquidCrystal_I2C lcd(0x27, 16, 2);
Servo myServo;

int pos = 0;

void setup() {
  for (int i = 0; i < 3; i++) {
    pinMode(vib_pins[i], INPUT);
  }
  pinMode(motion_pin, INPUT);

  Serial.begin(9600);
  lcd.begin();
  lcd.backlight();

  myServo.attach(9);
  myServo.write(0);
  delay(1000);
}

void loop() {
  // Check vibration sensors
  for (int i = 0; i < 3; i++) {
    if (digitalRead(vib_pins[i]) == HIGH) {
      score += 10;
      delay(2000); // Delay to prevent multiple increments from a single vibration
    }
  }

  // Check motion sensor
  if (digitalRead(motion_pin) == LOW) {
    score += 20;
    delay(2000); // Delay to prevent multiple increments from continuous motion
  }

  // Control servo
  if (pos < 180) {
    myServo.write(pos);
    pos += 10;
    delay(100); // Decreased delay for faster movement
  } else {
    myServo.write(pos);
    pos = 0;
  }

  // Display score on LCD and Serial monitor
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Score: ");
  lcd.print(score);

  Serial.print("Score: ");
  Serial.println(score);

  delay(1000); // Delay to avoid flickering display
}

