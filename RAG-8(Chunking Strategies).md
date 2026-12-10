
### 1) Fixed-size Chunking:
  -> Cut every N characters. Simple as scissors.
  -> Split text into chunks of equal size - like cutting a pizza into 8 same-size slices, even if some toppings get split in half.

  PROS:
    Fast, dead simple
  CONS:
    Breaks sentences mid-word

### 2) Recursive Chunking:
  -> Try big splits first. Then smaller. Then smaller
  -> Try splitting by paragraph first. Too big? Try sentences. Still too big? Try words. It keeps zooming in until pieces fit
