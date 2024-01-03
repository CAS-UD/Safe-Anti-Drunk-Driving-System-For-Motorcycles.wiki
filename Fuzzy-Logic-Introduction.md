This is a compilation of some terms that we must be clear about before understanding how Fuzzy Logic works in a system.

### Sets
In classical sets, the boundary is sharp and well-defined. An element either fully belongs to the set or does not belong at all. There is no ambiguity regarding the membership of an element in the set. <br>

In fuzzy sets, the boundary is fuzzy and gradual. Elements at the boundary have intermediate degrees of membership, meaning they partially belong to the set. There is no abrupt transition between belonging and not belonging.

[comment]: <> (Imagen de conjuntos)
<p align="center">
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/108906031/cecf3043-8ed0-4fc5-aaf2-59f3b5552ba9">
	<img align="center" alt="i" src="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/108906031/c5b65cf5-553c-42a1-89f4-0e4e67ed0361" width="45%">
</picture>
</p>


### Membership function

The membership function is expressed mathematically and assigns a value between 0 and 1 to each element, indicating the extent to which that element belongs to the fuzzy set. Values closer to **1** indicate _stronger membership_ in the set, while values closer to **0** indicate _weaker membership_.

[comment]: <> (Imagen de las 4 funciones de membresía)
<p align="center">
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/108906031/b3746f5f-173c-4428-bc29-a62d2a27104a">
	<img align="center" alt="i" src="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/108906031/ec36486d-565a-41ab-933d-e0c46e7858bb" width="45%">
</picture>
</p>

Triangular and trapezoidal membership functions are widely favored in fuzzy logic due to their _simplicity_ and _ease of interpretation_. The triangular function, defined by **three** parameters, offers a gradual transition that is easy to understand. The trapezoidal function, with **four** parameters, is versatile and allows for smoother transitions between membership and non-membership. Overall, their simplicity and intuitive representation of the relationship between membership and non-membership make them common choices in various fuzzy logic applications.

[comment]: <> (Imagen de las 2 funciones de membresía más utilizadas)
<p align="center">
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/108906031/cfc8f37f-f67c-4155-8e08-5eba8e91ec8f">
	<img align="center" alt="i" src="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/108906031/f516dddc-480f-4157-82ab-263556a69704" >
</picture>
</p>


> [!NOTE]
> The formulas for each one differ slightly.

### Linguistic Variable
A linguistic variable is a variable whose values are linguistic terms, words, or phrases that describe properties of an object or situation. Unlike variables in classical logic that take precise values, linguistic variables use terms like “high”, “low”, or “medium” to represent the inherent imprecision in natural language.

### Universe of Discourse
Refers to the complete set of possible values that a variable, whether numerical or linguistic, can take. It is the range or domain in which the variable exists and defines all possible instances that can be considered.

[comment]: <> (Lingüistica)
<p align="center">
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/90933717/f38ddd07-8db6-4f9f-87dd-67fa63b1ea24">
	<img align="center" alt="i" src="https://github.com/CAS-UD/Safe-Anti-Drunk-Driving-System-For-Motorcycles/assets/90933717/7c9b0742-23b2-4afe-8e92-d2f340a65286" width="45%">
</picture>
</p>


































