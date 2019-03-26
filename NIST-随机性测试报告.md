我们利用NIST（美国标准局）提供的随机性test suite对我们的随机数进行了测试。

## 测试代码
我们公开的测试代码在https://github.com/wanghs09/randgen 。

## 随机数样例
测试的数据为1,212,210组数据，二进制编码，如下图所见
```console
1000011010001010001100000010001101011000100010101110101110001000
0101000001000010111101100111111110101011001011011111010101101000
0010111010001100100111000001010111110101110110110111111101001011
0111101001001001111100110010110100011101111001100010001100100000
1111011110101110010110110000111001011110101111101001000010000100
0110110111000111111100100101010111011011110101011110010000011100
```
## 测试报告
最终的测试报告如下，所有测试样例都通过。
```console
------------------------------------------------------------------------------
RESULTS FOR THE UNIFORMITY OF P-VALUES AND THE PROPORTION OF PASSING SEQUENCES
------------------------------------------------------------------------------
   generator is <data/sp800test.log>
------------------------------------------------------------------------------
 C1  C2  C3  C4  C5  C6  C7  C8  C9 C10  P-VALUE  PROPORTION  STATISTICAL TEST
------------------------------------------------------------------------------
  3   7   6   9   8   5   6  10   4   6  0.602458     64/64      Frequency
  8   7   7   6   3   4   7   5   6  11  0.568055     63/64      BlockFrequency
  3   7   6   6   7  11   9   4   5   6  0.500934     64/64      CumulativeSums
  4   8  10   9   4   7   5   7   7   3  0.500934     64/64      CumulativeSums
  6   4   8   8   6   5   5   7   5  10  0.804337     63/64      Runs
 10   4   6  10   8   1   5   6   9   5  0.178278     63/64      LongestRun
  3   7   7   8   2   6  10   6   7   8  0.468595     64/64      Rank
  4   9  13   4   7   5   4  11   6   1  0.015963     64/64      FFT
 10   8   7   6   8   5   5   7   4   4  0.739918     63/64      NonOverlappingTemplate
  9   4   5   7   9   9   6   5   7   3  0.602458     64/64      NonOverlappingTemplate
  4   4   8   8   4   5  10   6  10   5  0.437274     64/64      NonOverlappingTemplate
  4  10   2   4   7   9   5   9   8   6  0.299251     64/64      NonOverlappingTemplate
  3  11   8  10   6   7   6   6   4   3  0.253551     63/64      NonOverlappingTemplate
  6   5   8   9   2  11   8   3  10   2  0.054199     62/64      NonOverlappingTemplate
 11   4   6   3   6   4  10   2   9   9  0.082177     61/64      NonOverlappingTemplate
  6   8   4   4   3   7   3  13   9   7  0.090936     63/64      NonOverlappingTemplate
 14   4   4   4   8   4   8   7   9   2  0.025193     63/64      NonOverlappingTemplate
  5   9   7   3   4   7   6   7  10   6  0.637119     62/64      NonOverlappingTemplate
 10   6   7   5   4   9   4   8   5   6  0.671779     63/64      NonOverlappingTemplate
  7   8   6   8   4   3   5   7  10   6  0.671779     63/64      NonOverlappingTemplate
  9  10   7   6   5   5   7   4   4   7  0.706149     63/64      NonOverlappingTemplate
  8   5   3   5  12   7   8   4   5   7  0.324180     62/64      NonOverlappingTemplate
  2   4   4  10  10   6   9   8   7   4  0.195163     64/64      NonOverlappingTemplate
  9   6   9  10   8   2   3   5   6   6  0.299251     64/64      NonOverlappingTemplate
  7  11   7   7   8   6   2   3   7   6  0.378138     64/64      NonOverlappingTemplate
  5   4   7   8   3   8   8   6   9   6  0.739918     64/64      NonOverlappingTemplate
  6   6   7   7   8   4   4   9   8   5  0.862344     62/64      NonOverlappingTemplate
  6   9   4   5   6   9   8   4   8   5  0.739918     64/64      NonOverlappingTemplate
  7   3  11   5   3   4   9   7   5  10  0.178278     63/64      NonOverlappingTemplate
  8   2   8   4   5   6   9  10   6   6  0.437274     64/64      NonOverlappingTemplate
  4  10   7   4   4   4  10  13   4   4  0.039244     63/64      NonOverlappingTemplate
  8   7   5   7   6   5   4  14   6   2  0.082177     64/64      NonOverlappingTemplate
  8   5   5   6   4   9  11   4   5   7  0.500934     64/64      NonOverlappingTemplate
  6  10   7   5   7   6   5   7   5   6  0.931952     64/64      NonOverlappingTemplate
  8   2   4  11   8   7   5   3  10   6  0.148094     64/64      NonOverlappingTemplate
  7   4   9   2   6   6   7   4  11   8  0.299251     63/64      NonOverlappingTemplate
  9   9   4  10   9   6   3   6   2   6  0.213309     62/64      NonOverlappingTemplate
  9   8   3   7   8   6   5   8   8   2  0.468595     63/64      NonOverlappingTemplate
  9   6   7  10   5   6   4   8   3   6  0.602458     63/64      NonOverlappingTemplate
  6   6   4   2  11   4   5  10   6  10  0.134686     63/64      NonOverlappingTemplate
  5   8   6  10   7   7  10   5   2   4  0.350485     64/64      NonOverlappingTemplate
  5  11   7   6   5   5   6   1   8  10  0.195163     62/64      NonOverlappingTemplate
  6  10   6   1   4  10  11   6   2   8  0.039244     62/64      NonOverlappingTemplate
  9  11   3   8   6   8   3   5   3   8  0.195163     63/64      NonOverlappingTemplate
  2   6   9   8  10   5   7   3   4  10  0.178278     64/64      NonOverlappingTemplate
  6   4   8   5   9   6   8   5   5   8  0.862344     63/64      NonOverlappingTemplate
  5   5  11   6   6   3   3   6  10   9  0.232760     64/64      NonOverlappingTemplate
  7   5   5  12   4  10   7   5   6   3  0.232760     64/64      NonOverlappingTemplate
  2   7   9   3   6   2  10   9  12   4  0.022503     64/64      NonOverlappingTemplate
  5   7   6   6  13   5   2   4  10   6  0.100508     64/64      NonOverlappingTemplate
  9   4  11   4   4   6   4   9   5   8  0.299251     61/64      NonOverlappingTemplate
 10   5  12   6   5   2   5   6   5   8  0.178278     63/64      NonOverlappingTemplate
 10   7   5  11   6   3   5   4   7   6  0.378138     63/64      NonOverlappingTemplate
  5   9   9   2   8   4   4  15   3   5  0.006196     64/64      NonOverlappingTemplate
 10   4   6  13   5   6   4   4   8   4  0.110952     63/64      NonOverlappingTemplate
  6   7   3   7   8   6   9   9   5   4  0.706149     63/64      NonOverlappingTemplate
  5   9   3   9   6   6   4   5  10   7  0.500934     64/64      NonOverlappingTemplate
  8   3  15   6  10   3   7   5   4   3  0.007880     63/64      NonOverlappingTemplate
  7   6   4   9   6   4   6   8  11   3  0.407091     64/64      NonOverlappingTemplate
  3   9   4  10   9   9   5   8   3   4  0.195163     64/64      NonOverlappingTemplate
  3   5   3   7  10   4   7   8   9   8  0.378138     64/64      NonOverlappingTemplate
  7   5   8  10   3   7   6   6   8   4  0.671779     61/64      NonOverlappingTemplate
  5   6   3   9   8   4   2   7  12   8  0.122325     64/64      NonOverlappingTemplate
  3   5   5  10   7  10   8   5   5   6  0.500934     64/64      NonOverlappingTemplate
  8   5   5   6   9   5   6   5   6   9  0.888137     63/64      NonOverlappingTemplate
  6   4   7   7   6   6   8   5   7   8  0.976060     64/64      NonOverlappingTemplate
  4   8   5   4  13   4   9   4   3  10  0.043745     64/64      NonOverlappingTemplate
  1   5  13   5  11   5   5   4   8   7  0.028181     64/64      NonOverlappingTemplate
  7   5   3   6   5   9   6   7   8   8  0.834308     64/64      NonOverlappingTemplate
  2   8   7   5   8   9  10   4   4   7  0.350485     64/64      NonOverlappingTemplate
  9   3   3   9   6   3   7   9   6   9  0.299251     63/64      NonOverlappingTemplate
  6   9   6   6   7   8   6   4   3   9  0.739918     64/64      NonOverlappingTemplate
  8   4   9   5   4   5  11   6   8   4  0.407091     63/64      NonOverlappingTemplate
  4   7   4   4   7   7   7   9  13   2  0.090936     64/64      NonOverlappingTemplate
  2   7  10   3   8   8   5   5   8   8  0.350485     64/64      NonOverlappingTemplate
  6   9   6   6   7   5   7   4   5   9  0.888137     64/64      NonOverlappingTemplate
  4   6   7   4   8   5   7   5   8  10  0.739918     62/64      NonOverlappingTemplate
  8   5   7   6   5   6   8   4   9   6  0.911413     63/64      NonOverlappingTemplate
  2   6   6   3   9   9   5   9  10   5  0.232760     64/64      NonOverlappingTemplate
  9   9   6  12   2   4   9   5   2   6  0.054199     64/64      NonOverlappingTemplate
  5   6   7   7  10   4   6   5   7   7  0.888137     64/64      NonOverlappingTemplate
  4   7   8   8   8   2   5  10   5   7  0.468595     64/64      NonOverlappingTemplate
 10   8   7   6   8   5   5   7   4   4  0.739918     63/64      NonOverlappingTemplate
  8   4   7   9   3   7   8   7   4   7  0.706149     63/64      NonOverlappingTemplate
  6   6   6   8   7   8   6   7   4   6  0.985035     64/64      NonOverlappingTemplate
  2   6   9   5   4   7   7   4   9  11  0.232760     64/64      NonOverlappingTemplate
  4   5   6  10   4   4  10   5   4  12  0.110952     64/64      NonOverlappingTemplate
  8   5   7   3   7   8   4   6   6  10  0.671779     64/64      NonOverlappingTemplate
  6  10   4   9   3   8   7   6   8   3  0.407091     63/64      NonOverlappingTemplate
  3   9   6   4   7   8   7   9   4   7  0.637119     64/64      NonOverlappingTemplate
  5   7   6   2   4   8   5   6  12   9  0.213309     63/64      NonOverlappingTemplate
  6   6   2   6   6  11   9   9   5   4  0.299251     64/64      NonOverlappingTemplate
  8   4   4   5   7   7   5   7  11   6  0.637119     64/64      NonOverlappingTemplate
  9   4   6   8   4   9   7   5   6   6  0.804337     63/64      NonOverlappingTemplate
 10   6   2   7   4   8   6   6   9   6  0.500934     63/64      NonOverlappingTemplate
  8   8   2   9   7   5   6   7   9   3  0.437274     63/64      NonOverlappingTemplate
  5   6   7   5   7   5   7   5   4  13  0.350485     64/64      NonOverlappingTemplate
  6   6   9   5  10   7   4   6   4   7  0.739918     64/64      NonOverlappingTemplate
  8   7   3   4   7  10   6   6   9   4  0.534146     64/64      NonOverlappingTemplate
  7   8   4  10   8   8   4   3   8   4  0.437274     64/64      NonOverlappingTemplate
  5   7   9   6   8   2   9   6   4   8  0.534146     62/64      NonOverlappingTemplate
 12   6   4   4   6   6   7   4   7   8  0.437274     64/64      NonOverlappingTemplate
  9   8  10   7   6   6   4   5   5   4  0.671779     63/64      NonOverlappingTemplate
  4  11   5   3   7   7  10   6   6   5  0.378138     63/64      NonOverlappingTemplate
  8   9   9   7   7   3   7   2   4   8  0.378138     63/64      NonOverlappingTemplate
  7   5   4   5   8  10   0  11  10   4  0.035174     63/64      NonOverlappingTemplate
  6   5   8   5   7   6   5   5   8   9  0.931952     64/64      NonOverlappingTemplate
  7   3   5   6   6  12   5   8   5   7  0.437274     64/64      NonOverlappingTemplate
  2   7   7   7   9   4   6   7   7   8  0.706149     64/64      NonOverlappingTemplate
  8   4   4   8   6   8   7   5   9   5  0.804337     63/64      NonOverlappingTemplate
  6   5   7  10   2   7  10   4   9   4  0.253551     64/64      NonOverlappingTemplate
  3   7   3   7  10   6   7  10   4   7  0.378138     64/64      NonOverlappingTemplate
  9   4   1  10   5   6   8   6   8   7  0.299251     62/64      NonOverlappingTemplate
  4   5  13   3  10   9   7   7   5   1  0.022503     64/64      NonOverlappingTemplate
  4   4   5   6  10   7   4  10   7   7  0.534146     63/64      NonOverlappingTemplate
  8   9   9   9   1   7   4   6   1  10  0.048716     64/64      NonOverlappingTemplate
  5   7   9   5   7   8   4   4   7   8  0.834308     62/64      NonOverlappingTemplate
 11   3   7   6   8   6   3   7   3  10  0.195163     64/64      NonOverlappingTemplate
  7   5   5   9   6   7   6   4   6   9  0.888137     63/64      NonOverlappingTemplate
  4   8   5   7  10   2   4   6  14   4  0.025193     64/64      NonOverlappingTemplate
  8   4   4   8   8  11   6   4   7   4  0.437274     64/64      NonOverlappingTemplate
  6   3   9   5   3  10   5   7  10   6  0.324180     62/64      NonOverlappingTemplate
  8   6   5   9   6   3   3   6   7  11  0.378138     63/64      NonOverlappingTemplate
  7   6   4   7   5   6   7   7   9   6  0.964295     64/64      NonOverlappingTemplate
 10   7   7   4   6   7   7   9   3   4  0.568055     60/64      NonOverlappingTemplate
  6   6   6   6   5   6   5   8   5  11  0.804337     64/64      NonOverlappingTemplate
  9   6   6   9   8   5   2   5   7   7  0.637119     64/64      NonOverlappingTemplate
  8   8   9   7   6   7   2   6   8   3  0.534146     63/64      NonOverlappingTemplate
  9   6   5  11   7   5   6   7   2   6  0.437274     63/64      NonOverlappingTemplate
  4   2   7   7   8   9  12   5   6   4  0.178278     63/64      NonOverlappingTemplate
  9   2   4   5   8   7   7   9   6   7  0.568055     64/64      NonOverlappingTemplate
  6   8  11   8   0   8   6   3   8   6  0.110952     64/64      NonOverlappingTemplate
  5   8   5   3   7   7   7   6   8   8  0.888137     63/64      NonOverlappingTemplate
  3   3   7   7  11   4   7  11   5   6  0.178278     63/64      NonOverlappingTemplate
  7   2   9   4   7   5   9  11   4   6  0.232760     63/64      NonOverlappingTemplate
  8   7   3   6   8   5   6  11   3   7  0.437274     64/64      NonOverlappingTemplate
 11   5   6   4   8  12   5   4   5   4  0.148094     63/64      NonOverlappingTemplate
  6   5   5   4   9   7   7   2  11   8  0.324180     64/64      NonOverlappingTemplate
  1   5   5   6   9  10   9  11   4   4  0.074177     64/64      NonOverlappingTemplate
 10   6   5   7   5   7   3  13   4   4  0.110952     64/64      NonOverlappingTemplate
  7  10   5   6   6   9   6   8   2   5  0.534146     63/64      NonOverlappingTemplate
  8   4   5   7   8  10   5   7   4   6  0.739918     62/64      NonOverlappingTemplate
  5   5   6   7   5   9   6   7  10   4  0.772760     63/64      NonOverlappingTemplate
  5   7   9   4   6   6  10   6   4   7  0.739918     64/64      NonOverlappingTemplate
  1   6  11   8   6   4   4   8   8   8  0.195163     64/64      NonOverlappingTemplate
 11   4   6   6   9   1   7   6   9   5  0.195163     63/64      NonOverlappingTemplate
  9   7   5   7   9   9   6   7   1   4  0.350485     64/64      NonOverlappingTemplate
  5   5  11   5   7   9   7   5   6   4  0.602458     64/64      NonOverlappingTemplate
  6  10   5  12   7   4   6   5   6   3  0.253551     63/64      NonOverlappingTemplate
  6   2   5   8   6   9   5   6   7  10  0.534146     63/64      NonOverlappingTemplate
  4   7   7   5   8   9   8   6   4   6  0.862344     64/64      NonOverlappingTemplate
  3   9   6  11   4   5  10   6   4   6  0.253551     63/64      NonOverlappingTemplate
  4  11   9   5   4  10   3   9   3   6  0.110952     63/64      NonOverlappingTemplate
  7   8   8  10   5   6   6   7   3   4  0.671779     64/64      NonOverlappingTemplate
  6   8   9   4   4   6   4   5   5  13  0.178278     64/64      NonOverlappingTemplate
  4   7   8   8   8   2   5  10   5   7  0.468595     64/64      NonOverlappingTemplate
  6   8   3  16   7   5   6   5   4   4  0.014216     62/64      OverlappingTemplate
  8   2   5   8   9   4   9   6   6   7  0.534146     64/64      Universal
  4   5   6   7   9   7   6   7   5   8  0.931952     63/64      ApproximateEntropy
  4   5   4   2   7   8   1   4   7   2  0.162606     43/44      RandomExcursions
  5   1   4   7   6   3   7   4   5   2  0.392456     43/44      RandomExcursions
  6   4   5   3   8   5   3   4   3   3  0.689019     43/44      RandomExcursions
  6   2   4   5   4   4   3   6   6   4  0.875539     43/44      RandomExcursions
  6   4   5   3   3   5   6   4   5   3  0.941144     43/44      RandomExcursions
  3   7   3   4   3   4   2   6   5   7  0.585209     44/44      RandomExcursions
  3   3   2   7   3   2   5   8   4   7  0.242986     44/44      RandomExcursions
  4   3   6   3   6   6   5   3   4   4  0.911413     44/44      RandomExcursions
  3   5   3   5   5   3   2   4   6   8  0.585209     44/44      RandomExcursionsVariant
  2   6   2   5   6   2   4   5   6   6  0.585209     44/44      RandomExcursionsVariant
  4   2   3   8   2   7   1   3   8   6  0.066882     44/44      RandomExcursionsVariant
  3   3   3   3   5   6   7   6   3   5  0.739918     43/44      RandomExcursionsVariant
  4   3   2   2   1   5  12   6   8   1  0.000954     43/44      RandomExcursionsVariant
  4   1   4   2   4   5   7   8   7   2  0.162606     43/44      RandomExcursionsVariant
  2   6   4   6   2   4   2   4   7   7  0.392456     43/44      RandomExcursionsVariant
  6   4   6   4   3   3   7   5   2   4  0.739918     43/44      RandomExcursionsVariant
  8   7   5   2   6   2   7   2   2   3  0.122325     43/44      RandomExcursionsVariant
  6   5   0   6   6   4   4   6   7   0  0.105618     43/44      RandomExcursionsVariant
  3   5   3   6   3   6   5   4   8   1  0.392456     44/44      RandomExcursionsVariant
  2   6   5   0   6   7   6   5   3   4  0.275709     44/44      RandomExcursionsVariant
  2   6   7   4   0   3   7   6   3   6  0.162606     44/44      RandomExcursionsVariant
  2   4   5   6   6   3   2   6   1   9  0.122325     44/44      RandomExcursionsVariant
  2   4   6   5   2   8   2   5   4   6  0.392456     44/44      RandomExcursionsVariant
  1   4   4   8   1   3   5   6   6   6  0.213309     44/44      RandomExcursionsVariant
  1   4   3   5   6   3   4   6   8   4  0.437274     43/44      RandomExcursionsVariant
  1   2   4   8   5   3   3   7   4   7  0.186566     44/44      RandomExcursionsVariant
 10   4   4   5   8   7  12   5   5   4  0.213309     62/64      Serial
 10   8   7   6   7   3   5   7   5   6  0.772760     63/64      LinearComplexity


- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
The minimum pass rate for each statistical test with the exception of the
random excursion (variant) test is approximately = 60 for a
sample size = 64 binary sequences.

The minimum pass rate for the random excursion (variant) test
is approximately = 41 for a sample size = 44 binary sequences.

For further guidelines construct a probability table using the MAPLE program
provided in the addendum section of the documentation.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```