---
layout: default
title: About
permalink: /about/
description: About Bankole Makanju and how to get in touch.
---

[← back]({{ '/' | relative_url }})

# {{ page.title }}

I'm Bankole Makanju. I grew up in Lagos, Nigeria, and now live in the Seattle area.

I work in product at Meta. I also co-host [Afrobility](https://afrobility.com/), a podcast about
how African businesses make money.

I write here about African tech, how we build products and, occasionally, other things that interest me
(e.g., [how I found out my secondary school song was plagiarized](/2021-01-22/kc-lagos-qmgs-walsall)).

<nav class="about-links" aria-label="Find me elsewhere">
  <a href="https://www.linkedin.com/in/bmakanju/">LinkedIn</a>
  <a href="https://x.com/zeroplustwo_">X</a>
  <a href="https://github.com/brm444">GitHub</a>
  <a href="https://afrobility.com/">Afrobility</a>
</nav>

*Views are my own.*

<form action="https://formspree.io/mgezoeeg" method="post" id="contact-form" aria-labelledby="contact-title">
  <h2 id="contact-title">Get in touch</h2>
  <div hidden>
    <input type="text" name="website_url" tabindex="-1" autocomplete="off" />
  </div>
  <label for="contact-name">Name</label>
  <input id="contact-name" type="text" name="name" autocomplete="name" required />
  <label for="contact-email">Email</label>
  <input id="contact-email" type="email" name="_replyto" autocomplete="email" required />
  <label for="contact-message">Message</label>
  <textarea id="contact-message" name="message" rows="4" minlength="5" required></textarea>
  <button type="submit">Send message</button>
  <input type="hidden" value="{{ '/thanks/' | absolute_url }}" name="_next" />
  <input type="hidden" name="_captcha" value="false" />
</form>

<script>
(function() {
  'use strict';
  var form = document.getElementById('contact-form');
  if (!form) return;

  // Honeypot validation
  var honeypot = form.querySelector('input[name="website_url"]');

  form.addEventListener('submit', function(e) {
    // Validate honeypot field (should be empty)
    if (honeypot && honeypot.value.trim() !== '') {
      console.warn('Spam detection: honeypot field filled');
      e.preventDefault();
      alert('Form submission failed. Please try again.');
      return false;
    }

    // Basic form validation
    var name = form.querySelector('input[name="name"]').value.trim();
    var email = form.querySelector('input[name="_replyto"]').value.trim();
    var message = form.querySelector('textarea[name="message"]').value.trim();

    // Validate name
    if (name.length === 0) {
      e.preventDefault();
      alert('Please enter your name.');
      return false;
    }

    // Validate email format
    var emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) {
      e.preventDefault();
      alert('Please enter a valid email address.');
      return false;
    }

    // Validate message length
    if (message.length < 5) {
      e.preventDefault();
      alert('Please enter a message with at least 5 characters.');
      return false;
    }

    // Prevent excessive URLs in message (common spam indicator)
    var urlCount = (message.match(/https?:\/\//g) || []).length;
    if (urlCount > 2) {
      e.preventDefault();
      alert('Your message contains too many links. Please reduce the number of URLs.');
      return false;
    }

    // All validations passed
    return true;
  });
})();
</script>

<footer class="about-footer">
  {% include buttondown.html %}
</footer>
