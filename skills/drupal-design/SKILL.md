---
name: Drupal design rules
description: Drupal design edit rules. Use when editing Drupal source from Design Mode or for design changes in that stack.
trigger: manual
---
# Drupal: Design Mode edit rules

Drupal theme. Turn on Twig development mode for the session (twig.config debug: true in development.services.yml); never in production settings.
Edit the active custom theme only; never core, contrib or vendor.
Components are Single Directory Components: name.twig + name.component.yml (props schema) + name.css. Add CSS to the component or to a library in <theme>.libraries.yml, then attach it.
Translate text with |t or {% trans %}; never hard-code text that belongs in content fields. Respect cache tags and contexts when adding variables.
