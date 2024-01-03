A fuzzy inference system is a logical framework that uses rules based on fuzzy logic to make inferences from **imprecise** or **uncertain** data.<br>
It consists of three main components:
1. Input variables.
2. Fuzzy rules.
3. Output variables.

[comment]: <> (Imagen Simple de un FIS)
<p align="center">
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/90933717/2314eb8f-c9f3-4ee8-b7b2-8840ee88af15">
	<img align="center" alt="i" src="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/90933717/d9139d60-2aeb-4524-8716-47009974555b" width="65%">
</picture>
</p>

Establish relationships between input and output variables, and output variables produce fuzzy results that can be interpreted.<br><br>
But breaking this down a little further, it can be seen as follows:

[comment]: <> (Imagen Simple de un FIS DESGLOSADA)
<p align="center">
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/90933717/4cc3e4b7-7622-4f77-aa73-9479a2a542ee">
	<img align="center" alt="i" src="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/90933717/e3145ad0-0d60-413b-b1e8-aff270f8f95d" width="55%">
</picture>
</p>

### Fuzzifier
The fuzzifier converts the precise values of the input variables into fuzzy values. The fuzzifier converts the precise values of the input variables into fuzzy values.

### Fuzzy Inference Module
The fuzzy inference module contains the fuzzy rules that describe the relationships between input and output variables. Each fuzzy rule establishes how the output variable should be inferred based on the fuzzy values of the input variables.

### Fuzzy Rule Systems:
These are logical rules that define relationships between input and output variables. For example, if the temperature is “high” and humidity is “low,” then activate the air conditioning. These rules are the heart of the fuzzy inference system.

### Defuzzifier
The defuzzifier converts the fuzzy results from the fuzzy inference module into precise values or actions. For example, if the fuzzy output is “activate the air conditioning” with a certain degree of membership, the defuzzifier produces a concrete action, such as setting the temperature to 22 degrees.