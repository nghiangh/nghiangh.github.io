---
title: Introduction
slug: introduction
topics: [probability]
order: 0
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

This topic is constructed for students in Data Science major of the University of Information Technology, VNU-HCM, provides them with the solid backgrounds on modern theories of mathematics such as metric space, topological space, and measure space. Different from other traditional books or tutorials, I developed the theories and demonstration using Lebesgue integral language and positive measures, which is closer to famous text books in probability and statistics.

I structured this topic into two main parts: 7 posts for foundation, which will be discussed in more details in functional analysis topics (will be official in near future), and 9 posts for the fundamental structures and charactertistics of probability theory, including the two influent laws.

The brief introduction of each post is as follows:

- **Metric Space:** Providing students with the concepts of measuring distance between any two objects in a set. From the intuition of distance, I introduce the concept of openness and closeness, and how these two properties can be preserved under set operations.

- **Topological Space:** Not all space allows us to define a metric or to measure distance. In such case, how can we describe the concept of openness and closeness without the definition of metric? We actually can do that by raising the characteristics of preserving openness and closeness of some set operators as the axioms of topological structure. Topological space is the most abstract structure in mathematics, hence it provides us many effective and powerful tools for analyzing various important properties, such as limits, convergence, and continuity.

- **Measurable Space:** Treating each atomic event as an evidence of a event, mathematicians define an event is a collection of some automic events. Then whenever an automic event occurs, it means that event happens. Intuitively, we model the co-occurance of events via their intersection, while their union describe the optional in their occurence: or this event, or the other event, or not anyone. Measurable space describe structure that is stable under the difference and infinitely countable union (which implies the stability inder the infinitely countable intersection) of sets. This is the important structure for studying the probability.

- **Measure Space:** Measurable space with a positive measure becomes a measure space. Positive measures are set functions (functions that assign a real value to a set) that satisfy some properties. Probabilistic measures are indeed positive measures with value in range $$[0 \dots 1]$$.

- **Positive Measure:** Providing in-depth discussion on the characteristics of positive measure, including special structure such as $$\pi-\text{system}$$ and $$\lambda-\text{system}$$, and showing how a positive measure is exists and unique on a $$\sigma-\text{algebra}$$ structure. This is an advanced topic, and students can skip this one in the first reading.

- **Lebesgue Integral:** Riemann integral provides a great tools in functional analysis, but it is not all the case the domain of the given function is straightforward for determining such integral. Lebesgue integral offers a powerful alternative. Most modern text books in probability and statistics use Lebesgue integral language, and theorems is more natural when being stated and proved using Lebesgue integral concepts.

- **Normed Space:** Measuring the quality of each element in a space is the role of norm. A vector space provided with a norm is a normed space. This space generalizes the Euclidean space. As random variable is a measurable function, the space of random variables is a normed space with the Lebesgue measure.

- **Random Variable:** Provide in-depth discussion on the properties of random variables, including its moments, expectation, as well as variance.

- **Expectaction:** In-depth analysis of expectation and its variants of random variables.

- **Distribution:** In-depth analysis distributions, including the mix and join distributions.

- **Independence:** Most real-world sampling processes assume the independent property of the random variables. This post studies the behaviour of various kinds of expectation under the independent assumption.

- **Special Families of Distribution:** Study the characteristics of distribution under some operation, such as scale and linearity, or the stability and infinitely divisbility.

- **Convergence of Random Variables:** Discuss the four mode of convergence of the random variables, which provides fundamental for the two law of large numbers.

- **Laws of Large Numbers:** Analysis on the Weak and Strong Law of Large Numbers (LLN).

- **Central Limit Theorem:** Analysis on the Central Limit Theorem.

Except some posts I noted directly, students should read posts in order to have solid backrounds for the next one.
