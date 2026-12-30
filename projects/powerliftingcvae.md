---
layout: project
type: project
image: img/reu-protein.png
title: "Probabilistic Prediction of Powerlifting Performance Using Conditional Variational Autoencoders"
date: 2026-12-18
published: true
labels:
  - Python
  - Pytorch
  - Machine Learning
  - CVAE
summary: "Implemented and tuned a small Conditional Variational Autoencoder to predict powerlifting performance"
---

The paper for this project can be found <a href="../pdf/powerliftingcvae.pdf">here</a>. The GitHub repo for this project is 
<a href="https://github.com/HunterVT/PowerliftingCVAE">here</a>.

## Abstract
Powerlifting is a sport where attempt selection and predictions of competition performance are of utmost
importance. The variability present when selecting attempts and within the sport make making accurate
predicions and forecasts of meet performance challenging. This project investigates the use of Conditional
Variational Autoencoders (CVAEs) to probabilistically predict an athlete’s heaviest successful lift for
each of squat, bench, and deadlift. Data from OpenPowerlifting was used and preprocessed, with a
total of 2,263,603 lift observations remaining after preprocessing. Two CVAEs were investigated and
tuned: a baseline CVAE conditioned on age, sex, bodyweight, and lift type, and an attempt informed
CVAE conditioned on the baseline features plus features describing the weight and outcome of attempts.
The models were evaluated using different metrics that quantified accuracy, calibration, and sharpness.
Multiple experiments were performed to investigate KL regularization strength, latent dimensionality,
and a domain specific lower bound. On the held-out test set of 226,848 observations, conditioning on
prior attempts improved model performance, with a reduction in Mean Absolute Error from 22.41kg to
3.84 kg alongside a smaller predcition interval width from 91.19kg to 11.97kg. However, the baseline
model achieves close to nominal coverage, while the attempt-informed model fell below that, indicating
overconfidence. Reducing KL divergence strength improved predictive performance, and imposing a
domain lower bound constraint got rid of invalid predictions while keeping comparable performance.
These results show promise for the potential of CVAEs being used for powerlifting performance prediction.

## Motivation
This project was for ICS 691C - Generative AI, where we were tasked to implement or use some form of machine learning or artificial intelligence for a problem. Being a powerlifter myself, I thought it would be a good project to implement and tune two different CVAEs to predict third attempts probabilistically. In addition, I investigated if conditioning on prior attempts would yield better results, and evaluate how well the models performed. 

## Takeaways 
This project allowed me to gain some experience using PyTorch and implementing a generative AI model. This project also gave me experience with preprocessing large amounts of data and evaluating how well a generative AI model performs. 