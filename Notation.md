## General Notation


* **Input Domain:** $\mathcal{X} \subseteq \mathbb{R}^d$

* **Data Distribution:** $x_{*}, y_{*} \mapsto \mathcal{D}_{*}$

* **True and Predicted Values from some output space:** $ (\mathcal{Y_{*}, \mathcal{\hat{Y}}_*})$

* **Parameter Spaces:** $(\Theta, \Psi, \Phi)$

---


## Model Specification Notation


The **Parametric Model** is given by $f_{*} : \mathcal{X} ; (\Theta, \Psi) \mapsto \mathcal{\hat{Y_{*}}}$, where "$;$" is used to seperate the input space from the parameter space.

The complete model is given by

$$ 
\large
f_{*} = f^{(head)}_{*} \cdot f^{(feat)}_{*}
$$

Where, 
* $f^{(feat)}_{*} (\cdot \, \, ; \theta \in \Theta) \longrightarrow$ is the "**feature extractor**" which is usually transferable across Pre-Training(PT) and Fine-Tuning(FT).

* $ f^{(head)}_{*} (\cdot \, \, ; \psi \in \Psi) \longrightarrow$ is the stage (PT/FT) specific head

---

## Loss Function

The loss function is denoted by $ \mathcal{L}_{*} : (\mathcal{\hat{Y}}_{*}, \mathcal{Y_{*}} ) \mapsto \mathbb{R} $, but for the sake of simplicity and completeness the authors also define a **"Expected Loss"**.

<!-- $$
\large
\mathbb{L}_{*} (\Theta, \psi_{*} ; \mathcal{D}_{*}) = \mathbb{E}_{\mathcal{D}} [\, \mathcal{L}_{*} \, (f_{*} \, (x_{*} \, ; \theta, \psi) \,  y_{*} )\, \,]
$$ --> 

<div align="center"><img style="background: white;" src="svg/iESJUtrZWz.svg"></div>

for the sake of simplicity, one can perceive the expected loss as a mapping, viz. <!-- $\mathbb{L}_{*} : \Theta, \Psi_{*} \mapsto \mathbb{R}$ --> <img style="transform: translateY(0.1em); background: white;" src="https://render.githubusercontent.com/render/math?math=%5Cmathbb%7BL%7D_%7B*%7D%20%3A%20%5CTheta%2C%20%5CPsi_%7B*%7D%20%5Cmapsto%20%5Cmathbb%7BR%7D">