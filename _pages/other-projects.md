---
layout: single
title: "Other Projects"
permalink: /other-projects/
author_profile: true
excerpt: "Selected research projects and competition work."
---

<div class="op-list">

<article class="op-item">
  <a class="op-media" href="{{ '/images/LLM_Fine_Tuning.png' | relative_url }}"><img src="{{ '/images/LLM_Fine_Tuning.png' | relative_url }}" alt="Chatbot Arena Human Preference Prediction"></a>
  <div class="op-body">
    <div class="pl-head"><p class="pl-title">LMSYS Chatbot Arena Human Preference Predictions</p><span class="pl-tag">Kaggle Gold Medal</span></div>
    <p class="op-text">Developed an LLM preference prediction system using parameter-efficient fine-tuning of Gemma-2-9B and Llama-3.1-8B and weighted ensemble inference, earning a Kaggle gold medal.</p>
  </div>
</article>

<article class="op-item">
  <a class="op-media" href="https://arxiv.org/abs/2603.27422"><img src="{{ '/images/auv_tdoa.svg' | relative_url }}" alt="Multi-buoy TDOA localization diagram"></a>
  <div class="op-body">
    <div class="pl-head"><p class="pl-title"><a href="https://arxiv.org/abs/2603.27422">Predictive Modeling for Safe AUV Navigation</a></p><span class="pl-tag">MCM 2024</span></div>
    <p class="op-text">Combined multi-buoy TDOA multilateration with Kalman filtering for noise-robust localization and trajectory prediction. Scenario-specific uncertainty propagation models for normal navigation and propulsion failure generate time-varying search regions for recovery operations.</p>
  </div>
</article>

<article class="op-item">
  <a class="op-media" href="{{ '/images/MCU.png' | relative_url }}"><img src="{{ '/images/MCU.png' | relative_url }}" alt="Autonomous inventory management system"></a>
  <div class="op-body">
    <div class="pl-head"><p class="pl-title">Autonomous Inventory Management System</p><span class="pl-tag">Embedded Systems</span></div>
    <p class="op-text">Built an autonomous inventory management system that tracks items, expirations, and temperature in real time. Used an ATmega328p with a barcode scanner (UART), LCD, DS1631 sensor (I2C), and keypad, bridged to a Raspberry Pi over SPI. Integrated Firebase and a SwiftUI app for adding/removing items, viewing metadata, and receiving temperature alerts with instant two-way sync. Implemented a compact state machine for add/remove/info workflows with debounced inputs. Delivered hardware schematics, microcontroller firmware, a Pi client/server, and a complete mobile UI for autonomous, low-overhead inventory control.</p>
  </div>
</article>

</div>
