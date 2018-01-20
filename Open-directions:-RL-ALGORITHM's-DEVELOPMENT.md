*****
##### Questions related to development of RL algorithms intended to solve btgym tasks.
*****

**Note**: imitation, guided and meta- learning are active-research areas
aimed to find well-generalizable and robust to task shifts policies;
there is a fusion of model-free and model-based rl methods,
representation techniques and implementation options; research topics 
outlined here may be closely interrelated.
*****

### State feature search:

**Idea**: Learn state space embedding with relevant features:

- beta-VAE autoencoder -- learning disentangled generative factors
(DARLA).

- structuring convolution encoder to promote relevant features

**Pros**: can learn efficient general state representations → find generalizable
policies

**Cons**: can learn irrelevant features; usually trained wit sq. error, but our
specific is finding local price minima and maxima (+something else?);

**Maybe**:

- construct additional domain-specific terms to encoder train loss to
promote relevant features;

- construct convolution encoder such as learnt features represent local
price min/max;

**Links**:

[DARLA: Improving Zero-Shot Transfer in Reinforcement
Learning](https://arxiv.org/pdf/1707.08475.pdf)

[beta-VAE paper](http://www.matthey.me/publication/beta-vae/), and its
[SCAN extension](https://arxiv.org/abs/1707.03389)

and related [Deep Variational Information
Bottleneck](https://arxiv.org/pdf/1612.00410.pdf) paper;

[Deep Spatial Autoencoders for Visuomotor
Learning](https://arxiv.org/abs/1509.06113)

[Chelsea Finn CS294-112 lecture
video](https://youtu.be/vRkIwM4GktE?list=PLkFD6_40KJIznC9CDbVTjAF2oyt8_VAe3) - excellent topic intro

**Aux**: make learnt features visualization applet, add to tensorboard
images: \[[simple solution from keras
blog](https://blog.keras.io/how-convolutional-neural-networks-see-the-world.html)\]

*****

### Reward shaping search:

**Links** :

CS 294-112 spring'17 Lecture 6
[slides](http://rll.berkeley.edu/deeprlcoursesp17/docs/lec6.pdf) and
[video](https://www.youtube.com/watch?v=Fauwwkiy-bo&index=16&list=PLkFD6_40KJIwTmSbCv9OVJB3YaO4sFwkX)

*****

### Meta-learning:

**MAML**

**Idea**: MAML with asynchronous setup (i.e. A3C)

**Pros**: finding generalizable policy;

**Cons**: active research area; generic maml algorithm may not be
scalable to our domain; may need some implementation tricks such as in
here: [One-Shot Visual Imitation Learning via
Meta-Learning](https://arxiv.org/pdf/1709.04905.pdf).

**Links**:

[Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks
(MAML)](https://arxiv.org/abs/1703.03400)

[Meta-SGD: Learning to Learn Quickly for Few-Shot
Learning](https://arxiv.org/abs/1707.09835)

[Learning To Reinforcement Learn](https://arxiv.org/pdf/1611.05763.pdf)
(RL\^2 simple framework idea)

[Learning to Learn: Meta-Critic Networks for Sample Efficient
Learning](https://arxiv.org/pdf/1706.09529.pdf)

[Meta-Learning with Temporal
Convolutions](https://arxiv.org/pdf/1707.03141.pdf)

[Learning to Generalize: Meta-Learning for Domain
Generalization](https://arxiv.org/pdf/1710.03463.pdf)

**Guided policy search + meta-learning**:

**Idea**: fit local policies (for single or several episodes of data)
and use it as an expert demonstrating correct actions. Use direct
actions imitation loss. Can use it as meta-learning loss (\~MAML) on
target (\~trial test) data;

**Pros**: speed-up learning process, cut off irrelevant policy space
regions

**Cons**: need computation time to fit local models; Unclear: is it better or not to
use direct actions imitation loss vs just testing model on target data
(like in original MAML formulation); local model parameterizing choice?

**Links**:

[Overcoming Exploration in Reinforcement Learning with
Demonstrations](https://arxiv.org/abs/1709.10089)

[End-to-End Training of Deep Visuomotor
Policies](https://arxiv.org/pdf/1504.00702.pdf) -- links to optimal
control theory, notation shortlist

*****

### Agent architecture search:

**Idea**: fit different algorithm implementations to btgym domain;

[ACER](https://arxiv.org/pdf/1611.01224.pdf)

[ACKTR](https://arxiv.org/pdf/1708.05144.pdf) -- are LSTM's layers in
for K-FAC optimizer?

Etc.

**Pros**: may perform better;

**Links**:

[Asynchronous Methods for Deep Reinforcement
Learning](https://arxiv.org/abs/1602.01783) - modern classics on
DeepMind

[Reinforcement Learning with Unsupervised Auxiliary
Tasks](https://arxiv.org/abs/1611.05397)

[Learning To Navigate In Complex
Environments](https://arxiv.org/pdf/1611.03673.pdf)

[Proximal Policy Optimization
Algorithms](https://arxiv.org/abs/1707.06347)