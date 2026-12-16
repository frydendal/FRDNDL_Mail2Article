# Article media and Read More

Mail2Article can treat the first eligible image in an email differently from later inline images.

## Helix Ultimate
When configured for Helix Ultimate, the leading eligible image is assigned to Helix Blog Media / Featured Image. Later inline images remain in the body.

## Standard Joomla
When configured for standard Joomla images, the leading image is assigned to both Intro Image and Full Article Image fields. Later inline images remain in the body.

## Read More
The optional Read More feature inserts Joomla's `<!--break-->` marker after the first meaningful paragraph. It should not be inserted more than once.

The Helix Ultimate leading-image and Read More behaviour was visually accepted on test05 by the project owner. Standard non-Helix behaviour still requires its own live acceptance test for a production release.
