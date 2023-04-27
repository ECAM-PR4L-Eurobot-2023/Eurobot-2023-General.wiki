# Scope

The scope of this document is to explain how the robot is able to find its way around the map.

Before compute the position of the robot on the map, we have to get the displacement information from encoders.

![Eurobot board](https://www.eurobot.org/wp-content/uploads/2022/10/general_3quart-trans.png)

# Encoders

During the project, we used [Baumer ITD 01 B14](https://www.baumer.com/medias/__secure__/Baumer_ITD-01-B14_EN_20200206_DS.pdf?mediaPK=8991993266206). This is a quadratic encoder, meaning that you retrieve the displacement information from two signals. The phase difference of the two signals gives you information about the rotation.

![Quadratic encoders](https://www.dynapar.com/hs-fs/hubfs/uploadedImages/_Site_Root/technology/encoder_basics/quadrature.jpg?width=350&name=quadrature.jpg)

## Coding

On the programming side, we put each input of the encoders on an interrupt pin. In each ISR, we check the state of the other encoder input, if it is at 0 then we increment/decrement the encoder's counter.

```C
void isr_a(void *arg) {
  if (arg == NULL) {
    return;
  }

  Encoder *encoder = (Encoder *)arg;
  const SingleEncoder *encoder_b = encoder->get_encoder_b();

  if (gpio_get_level(encoder_b->pin) == 0) {
    encoder->decrement_counter();
  }
}
```

## Metrics conversion

At the end of each interruptions, we get a certain number of ticks. But in our case, we work with the metric unit system. We then proceed with a conversion.

First, we need to know the encoder's wheel circumference:

$circumference = \pi * wheelDiameter$

Here is the distance in meter made by an encoder:

$distance = circumference / ticksPerTurn$

> **_NOTE_:** Our encoder has a resolution of 1024 ticks per turn.

## Speed

To get the speed of an encoder, we need to know the distance evolution during a certain period of time $dT$.

$speed = (distance - memDistance) / dT$

# Odometry

Odometry: Use of data from motion sensors to estimate change in position over time. [Odometry Wikipedia](https://en.wikipedia.org/wiki/Odometry)

![Robot Odometry](https://gm0.org/en/latest/_images/coordinate-frame.png)

At the time $t_0$, the robot had the following coordinates called as the **pose**:

$$\begin{pmatrix}
x_0\\
y_0\\
\theta_0
\end{pmatrix}$$

Then, every $dT$ we will update the pose.

$$\begin{pmatrix}
x\\
y\\
\theta
\end{pmatrix} = 
\begin{pmatrix}
x_0\\
y_0\\
\theta_0
\end{pmatrix} + 
\begin{pmatrix}
\Delta x\\
\Delta y\\
\Delta \theta
\end{pmatrix}$$

## Change in position

To know the change in position, we have to make an addition/subtraction between the two encoder counters. We denote $L$ the distance between the encoder wheels.

$$\Delta \theta = \frac{\Delta x_l - \Delta x_r}{L}$$ 

$$\Delta x_c = \frac{\Delta x_l + \Delta x_r}{2}$$

We can know calculate our relative change.

$$
\begin{pmatrix}
\Delta x \\
\Delta y \\
\Delta \theta
\end{pmatrix} = 
\begin{pmatrix}
\Delta x_c * sin(\theta_0) \\
\Delta x_c * cos(\theta_0) \\
\Delta \theta
\end{pmatrix}
$$

# References

* [Odometry Wikipedia](https://en.wikipedia.org/wiki/Odometry)
* [Odometry gm0](https://gm0.org/en/latest/docs/software/concepts/odometry.html)
* [Baumer ITD 01 B14](https://www.baumer.com/medias/__secure__/Baumer_ITD-01-B14_EN_20200206_DS.pdf?mediaPK=8991993266206)