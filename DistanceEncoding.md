# Encoder - Distance Encoding

AmbiEncoder comes with four different distance encoding options.

## Standard

This encoding is based on: Martin Neukom - Ambisonics User Defined Opcodes for Csound. The radius of the unit circle around the coordinate origin can be defined (default 0.1). Therefore the distance is being scaled according to this radius:

$$ scaledDistance = distance* { 1 \over unitCircleRadius } $$

The following gains are applied:

| Channel | Formula |
| --- | --- |
| W | $atan(scaledDistance*{PI \over 2}) \over scaledDistance*{PI \over 2}$ |
| All other | $(1-e^{-scaledDistance})*{atan(scaledDistance*{PI \over 2}) \over scaledDistance*{PI \over 2}}$ |

## Advanced

This method is based on the formulas above, extended with two user-definable variables (advancedFactor, advancedExponent) that affect the shape of the curve **outside the unit circle**:

All channels are multiplied with the result of the following expression: pow(1 - advancedFactor * (distance - unitCircle), advancedExponent)

### Exponential and Inverse Proportional

These algorithms are approximations of the distance encoding algorithms used by the ICST MaxMSP Ambisonics Externals. The curve is separated into two sections, inside/outside the unit circle.

#### Inside (same formula for both algorithms)

| Channel | Formula |
| ------- | ------- |
| W | $1$ |
| All other | $(distance*{1 \over unitCircle})^{-centerCurve}*(1-dbUnit)+dbUnit$ |

#### Outside (for all channels)

| Method | Formula |
| ------ | ------- |
| Exponential | $10^{ (distance-unitCircle)*{-dbUnit \over 20}}$ |
| Inverse Proportional | ${(distance+(1-unitCircle))}^{-distanceAttenuation}$ |

## Air Absorption

Currently there is one possibility implemented, to simulate simplified air absorption. The basic idea is, to apply a first order low pass filter with a cut-off frequency that depends on the distance of the source from the center. The "intensity" parameter allows to adjust the impact of distance change on the filter. The formula used is as follows:

$$ f_{cutoff} = 20000*exp(-0.1*distance*intensity) $$

with:

$$ f_{cutoff} = max(f_{cutoff}, 10)$$
$$ f_{cutoff} = min(f_{cutoff}, {sampleRate \over 2})$$
