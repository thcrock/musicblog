---
layout: page
title: Bio
permalink: /bio/
---

{% assign caption = "Tristan playing guitar in concert" %}
<figure>
  <img src="{{ '/images/zhou_b_cropped.png' | relative_url }}" alt="{{ caption }}">
  <figcaption>{{ caption }}</figcaption>
</figure>

I'm a composer, bassist, and classical guitarist based in Chicago, IL. My performing experience, going back twenty-five years, spans rock, blues, jazz, and classical. This includes releasing the [Warbird Quartet LP](https://warbirdquartet.com/) in 2006.

I have two main projects at the moment:
- Composing, recording, and producing my music for various smaller ensembles. My first album, Adventure Suite, is scheduled for release on January 2, 2027.
- Performing with the [Chicago Community Classical Guitar Ensemble](https://www.chicagoguitarensemble.com/).

I love collaborating! if you'd like to work with me as either a composer or player, or have any other questions, use the form below.

<form class="contact-form" action="https://formspree.io/f/{{ site.formspree_id }}" method="POST">
  <label for="contact-email">Your email</label>
  <input type="email" id="contact-email" name="email" autocomplete="email" required>

  <label for="contact-message">Message</label>
  <textarea id="contact-message" name="message" rows="6" required></textarea>

  <!-- Hidden spam trap: bots fill it in, people don't, and Formspree drops those submissions. -->
  <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">

  <input type="submit" value="Send">
</form>
