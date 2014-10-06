The default result printer will likely not work so well with your CI and other
non-interactive systems. There are several solutions for this;

1. You may remain with the `phpunit` executable and printer which will work
   exactly like you expect it to.

2. There is an option for concise to use an alternate printer used for CI:
   `concise --ci` this will hide the progress bar and only update progress line
   no more than each percentage.

   The advantage of this over the traiditional `phpunit` executable is you will
   be able to see failures as they happen, rather than waiting till the end.
