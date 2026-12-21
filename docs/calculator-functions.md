# Calculator functions

Find a button or type a function directly. Choose Copy example and paste the expression into Calc. Each example shows the expected result in CalciteQuickSolve 1.1.0. Examples use RAD, Auto bit width and 12 significant digits.

[Expressions and graphs](calculator-functions.md#expressions)   [Scientific functions](calculator-functions.md#scientific)   [Programmer functions](calculator-functions.md#programmer)   [Hashes and encoding](calculator-functions.md#encoding)   [Statistics and probability](calculator-functions.md#statistics)   [Matrices, vectors and arrays](calculator-functions.md#matrix)   [AI and machine learning](calculator-functions.md#learning)   [Numerical methods and signal processing](calculator-functions.md#signal)   [More functions to type](calculator-functions.md#typed)   [Alternate names and operators](calculator-functions.md#aliases)   [Combine functions](calculator-functions.md#combine)

<a id="expressions"></a>

## Expressions and graphs

Type or paste one example at a time. Save or press Enter to keep the result as ans. A dollar sign marks your own variables and functions. Bare x and y are graph coordinates.

- **`+  −  *  /`** Multiplication and division take precedence over addition and subtraction.<br>
  `5+3*2` → `11`
- **`( )`** Group values to change the order of operations.<br>
  `2*(3+4)` → `14`
- **`%`** Find the remainder after division.<br>
  `5 % 2` → `1`
- **`Percent`** A trailing percent sign divides by 100.<br>
  `50%` → `0.5`
- **`Comparisons`** Compare values with <, <=, >, >=, == or !=.<br>
  `3 > 2` → `true`
- **`Logic`** Combine truth values with and, or, xor and not.<br>
  `true and false` → `false`
- **`$variable`** Assign a value, then reuse it by typing the same name.<br>
  `$tip=20` → `20`
- **`$function`** Define a function. After saving, $double(6) gives 12.<br>
  `$double(x)=2*x` → `$double(x) = 2 * x`
- **`ans`** A semicolon runs another statement. Each step can use the previous result.<br>
  `2+3; ans*4` → `5 ; 20`
- **`to`** Convert a quantity to another compatible unit.<br>
  `2 m to cm` → `200 cm`
- **`tau`** One full turn in radians, equal to twice pi.<br>
  `tau` → `6.28318530718`
- **`plot`** Draw one or more curves against x. Separate curves with commas.<br>
  `plot(sin(x), cos(x))` → `Two curves`
- **`plot3d`** Draw a surface with x and y as the horizontal coordinates.<br>
  `plot3d(sin(x) * cos(y))` → `A surface`

<a id="scientific"></a>

## Scientific functions

RAD measures angles in radians and DEG uses degrees. An explicit unit such as sin(30 deg) overrides the switch. The labels nCr and nPr insert combinations and permutations.

- **`sin`** Sine of an angle. Try sin(pi/2) in RAD or sin(90) in DEG for 1.<br>
  `sin(0)` → `0`
- **`cos`** Cosine of an angle.<br>
  `cos(0)` → `1`
- **`tan`** Tangent of an angle.<br>
  `tan(0)` → `0`
- **`asin`** Inverse sine. Returns the angle whose sine is the input.<br>
  `asin(1)` → `1.57079632679`
- **`acos`** Inverse cosine. Returns the angle whose cosine is the input.<br>
  `acos(0)` → `1.57079632679`
- **`atan`** Inverse tangent. Use atan2 for the quadrant of a point.<br>
  `atan(1)` → `0.785398163397`
- **`sinh`** Hyperbolic sine.<br>
  `sinh(1)` → `1.17520119364`
- **`cosh`** Hyperbolic cosine.<br>
  `cosh(1)` → `1.54308063482`
- **`tanh`** Hyperbolic tangent.<br>
  `tanh(1)` → `0.761594155956`
- **`ln`** Natural logarithm, the power of e that gives the input.<br>
  `ln(e)` → `1`
- **`log`** Base 10 logarithm. For another base b, use ln(x)/ln(b).<br>
  `log(100)` → `2`
- **`√`** Square root.<br>
  `sqrt(25)` → `5`
- **`abs`** Absolute value or complex magnitude.<br>
  `abs(-7)` → `7`
- **`floor`** Round down to the nearest integer.<br>
  `floor(3.8)` → `3`
- **`ceil`** Ceiling, round up to the nearest integer.<br>
  `ceil(3.2)` → `4`
- **`π`** Pi, the ratio of circumference to diameter.<br>
  `2*pi*5` → `31.4159265359`
- **`e`** Euler’s number, the natural logarithm base.<br>
  `e^2` → `7.38905609893`
- **`i`** Imaginary unit.<br>
  `3+4i` → `3 + 4i`
- **`(`** Opening parenthesis for grouping.<br>
  `(2+3)*4` → `20`
- **`)`** Closing parenthesis for grouping.<br>
  `2*(3+4)` → `14`
- **`[`** Opening square bracket for an array or matrix.<br>
  `[1,2,3]` → `[1, 2, 3]`
- **`]`** Closing square bracket for an array or matrix.<br>
  `[1,2,3]` → `[1, 2, 3]`
- **`x²`** Square a value.<br>
  `5^2` → `25`
- **`xʸ`** Exponentiation, raise a base to a power.<br>
  `2^8` → `256`
- **`!`** Factorial of a whole number.<br>
  `5!` → `120`
- **`mod`** Modulo, the remainder after division.<br>
  `mod(17,5)` → `2`
- **`nCr`** Combinations, choose items in any order.<br>
  `combinations(5,2)` → `10`
- **`nPr`** Permutations, count ordered selections.<br>
  `permutations(5,2)` → `20`
- **`round`** Round to the nearest integer or a number of decimal places.<br>
  `round(3.14159,2)` → `3.14`
- **`root`** Take the nth root. Enter the value first and the degree second. You can also type root(81,4).<br>
  `nthRoot(81,4)` → `3`
- **`exp`** Raise e to a power.<br>
  `exp(0)` → `1`
- **`log2`** Base 2 logarithm. Tells you which power of two gives the input.<br>
  `log2(256)` → `8`

<a id="programmer"></a>

## Programmer functions

Bit positions start at 0 on the right. Auto leaves signed operations unmasked and uses a 32-bit word for operations that need a width. To work with a byte, choose 8 or pass 8 as the final width argument. DEC takes the input base instead.

- **`AND`** Keep each bit set in both inputs.<br>
  `AND(12,10)` → `8`
- **`OR`** Keep each bit set in either input or both.<br>
  `OR(12,10)` → `14`
- **`XOR`** Set a bit where the inputs differ.<br>
  `XOR(12,10)` → `6`
- **`NOT`** Bitwise NOT, complement all bits.<br>
  `NOT(0,8)` → `255`
- **`NAND`** Invert the bitwise AND within the specified width.<br>
  `NAND(12,10,8)` → `247`
- **`NOR`** Set the bits that are clear in both inputs.<br>
  `NOR(12,10,8)` → `241`
- **`NXOR`** Set the bits where both inputs agree.<br>
  `NXOR(12,10,8)` → `249`
- **`ANDN`** Invert the first input, then AND it with the second.<br>
  `ANDN(12,10)` → `2`
- **`SHL`** Shift left.<br>
  `SHL(3,2)` → `12`
- **`SHR`** Shift right and copy the sign bit into the vacated places.<br>
  `SHR(-8,1)` → `-4`
- **`USHR`** Shift right and fill the vacated places with zeros.<br>
  `USHR(-1,1,8)` → `127`
- **`ROL`** Rotate left. Bits leaving the high end return at the low end.<br>
  `ROL(129,1,8)` → `3`
- **`ROR`** Rotate right. Bits leaving the low end return at the high end.<br>
  `ROR(1,1,8)` → `128`
- **`POPCNT`** Population count, count set bits.<br>
  `POPCNT(0b1011)` → `3`
- **`CLZ`** Count leading zeros.<br>
  `CLZ(1,8)` → `7`
- **`CTZ`** Count trailing zeros.<br>
  `CTZ(8,8)` → `3`
- **`BSET`** Bit set, turn on one bit.<br>
  `BSET(0,3)` → `8`
- **`BCLR`** Bit clear, turn off one bit.<br>
  `BCLR(15,2)` → `11`
- **`BTOG`** Bit toggle, flip one bit.<br>
  `BTOG(4,2)` → `0`
- **`BTEST`** Bit test, read one bit.<br>
  `BTEST(8,3)` → `1`
- **`BSWAP`** Reverse the bytes in a whole number of bytes. A 16-bit swap exchanges the high and low byte.<br>
  `BSWAP(0x1234,16)` → `13330`
- **`HEX`** Hexadecimal conversion.<br>
  `HEX(255)` → `0xFF`
- **`BIN`** Binary conversion.<br>
  `BIN(10)` → `0b1010`
- **`OCT`** Octal conversion.<br>
  `OCT(64)` → `0o100`
- **`DEC`** Read digits in a chosen base as a decimal value. Quote digits that include letters.<br>
  `DEC("FF",16)` → `255`
- **`0x`** Hexadecimal prefix.<br>
  `0xFF+1` → `256`
- **`0b`** Binary prefix.<br>
  `0b1010+1` → `11`
- **`0o`** Octal prefix.<br>
  `0o755+1` → `494`
- **`MASK`** Set the lowest n bits to 1.<br>
  `MASK(5)` → `31`
- **`BEXT`** Read a field from a word. The second argument is the first bit and the third is the number of bits.<br>
  `BEXT(0xAB,4,4)` → `10`
- **`BREV`** Reverse the order of bits in a word.<br>
  `BREV(1,8)` → `128`
- **`PARITY`** Return 1 for an odd number of set bits and 0 for even.<br>
  `PARITY(7)` → `1`

<a id="encoding"></a>

## Hashes and encoding

Use quotes for text. Text conversions work on UTF-8 bytes, including accented letters and emoji. Standard Base64 uses + and / with padding when needed. Its URL-safe form uses - and _ and omits padding. Hashes give a fixed digest. To recover the original text, use a reversible encoding.

- **`MD5`** MD5 digest for legacy checksum comparisons.<br>
  `md5("abc")` → `900150983cd24fb0d6963f7d28e17f72`
- **`SHA1`** SHA-1 digest for legacy checksum comparisons.<br>
  `sha1("abc")` → `a9993e364706816aba3e25717850c26c9cd0d89d`
- **`SHA256`** SHA-256 hash in lowercase hexadecimal.<br>
  `sha256("abc")` → `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`
- **`SHA384`** SHA-384 hash in lowercase hexadecimal.<br>
  `sha384("abc")` → `cb00753f45a35e8bb5a03d699ac65007272c32ab0eded1631a8b605a43ff5bed8086072ba1e7cc2358baeca134c825a7`
- **`SHA512`** SHA-512 hash in lowercase hexadecimal.<br>
  `sha512("abc")` → `ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a2192992a274fc1a836ba3c23a3feebbd454d4423643ce80e2a9ac94fa54ca49f`
- **`SHA3`** SHA3-256 hash in lowercase hexadecimal.<br>
  `sha3("abc")` → `3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532`
- **`BLAKE3`** BLAKE3 hash with a 32-byte output.<br>
  `blake3("abc")` → `6437b3ac38465133ffb63b75273a8db548c558465d79db03fd359c6cd5bd9d85`
- **`CRC32`** CRC-32 checksum used by ZIP and gzip.<br>
  `crc32("123456789")` → `cbf43926`
- **`A→HEX`** Encode UTF-8 text as hex bytes with an optional separator.<br>
  `ascii2hex("abc", ",")` → `61,62,63`
- **`HEX→A`** Decode compact or separated hex bytes as UTF-8 text.<br>
  `hex2ascii("61,62,63")` → `abc`
- **`B64ENC`** Encode UTF-8 text as standard Base64 with padding.<br>
  `base64encode("abc")` → `YWJj`
- **`B64DEC`** Decode standard Base64 to UTF-8 text.<br>
  `base64decode("YWJj")` → `abc`
- **`B64URL`** Encode UTF-8 text as unpadded URL-safe Base64.<br>
  `base64url(">>>???")` → `Pj4-Pz8_`
- **`UNB64U`** Decode URL-safe Base64 to UTF-8 text.<br>
  `base64urldecode("Pj4-Pz8_")` → `>>>???`
- **`URLENC`** Percent-encode a URL component.<br>
  `urlencode("hello world")` → `hello%20world`
- **`URLDEC`** Decode a percent-encoded URL component.<br>
  `urldecode("hello%20world")` → `hello world`

<a id="statistics"></a>

## Statistics and probability

Most functions accept a list such as [2,4,6] or separate arguments. Use stddev and var for a whole population, or std_s and var_s for a sample. Random examples show the range or distribution because the value changes on each evaluation.

- **`min`** Minimum value.<br>
  `min(8,3,5)` → `3`
- **`max`** Maximum value.<br>
  `max(8,3,5)` → `8`
- **`avg`** Average of all values.<br>
  `avg(2,4,6)` → `4`
- **`mean`** Arithmetic mean.<br>
  `mean([2,4,6])` → `4`
- **`median`** Median, the middle of sorted values.<br>
  `median(4,9,2)` → `4`
- **`mode`** Mode, the most frequent values.<br>
  `mode(1,2,2,3)` → `2`
- **`sum`** Summation of all values.<br>
  `sum(2,3,4)` → `9`
- **`count`** Element count.<br>
  `count([1,1,2])` → `3`
- **`dcount`** Distinct element count.<br>
  `dcount([1,1,2])` → `2`
- **`range`** Range, maximum minus minimum.<br>
  `range(3,5,9)` → `6`
- **`stddev`** Population standard deviation.<br>
  `stddev(2,4,6)` → `1.63299316186`
- **`var`** Population variance.<br>
  `var(2,4,6)` → `2.66666666667`
- **`prod`** Product of all values.<br>
  `prod(2,3,4)` → `24`
- **`P`** Percentile on a 0–100 scale. The last argument is the percentile. Values between ranks use linear interpolation.<br>
  `P([10,20,30,40,50],95)` → `48`
- **`iqr`** Subtract the 25th percentile from the 75th to measure the spread of the middle half.<br>
  `iqr([1,2,3,4,5])` → `2`
- **`mad`** Take the median distance from the median. A single extreme value has little influence.<br>
  `mad([1,2,9])` → `1`
- **`rms`** Root mean square. Square the values, average them, then take the square root.<br>
  `rms(3,4)` → `3.53553390593`
- **`corr`** Pearson correlation. A value of 1 means a perfect positive linear relationship.<br>
  `corr([1,2,3],[2,4,6])` → `1`
- **`cov`** Population covariance. Positive values mean the two lists tend to rise together.<br>
  `cov([1,2,3],[2,4,6])` → `1.33333333333`
- **`zscore`** Distance from the mean in standard deviations. Pass the value, mean and standard deviation.<br>
  `zscore(85,70,10)` → `1.5`
- **`gmean`** Geometric mean, useful for combining positive growth factors.<br>
  `gmean(2,8)` → `4`
- **`hmean`** Harmonic mean, useful for averaging rates over equal distances.<br>
  `hmean(2,4)` → `2.66666666667`
- **`wmean`** Weighted mean. Pair each value in the first list with its weight in the second.<br>
  `wmean([2,8],[1,3])` → `6.5`
- **`std_s`** Sample standard deviation.<br>
  `std_s(2,4,6)` → `2`
- **`var_s`** Sample variance.<br>
  `var_s(2,4,6)` → `4`
- **`linreg`** Fit a straight line to paired x and y values. Returns the slope, intercept and R² in that order.<br>
  `linreg([1,2,3],[3,5,7])` → `[2, 1, 1]`
- **`rand`** Uniform random number.<br>
  `rand(0,10)` → `0 ≤ result < 10`
- **`randi`** Random integer including both bounds.<br>
  `randi(1,6)` → `An integer from 1 to 6`
- **`randn`** Sample a normal distribution with mean 0 and standard deviation 1.<br>
  `randn()` → `A standard normal sample`
- **`npdf`** Height of the normal density curve at x. Optional arguments set the mean and standard deviation.<br>
  `npdf(0,0,1)` → `0.398942280401`
- **`ncdf`** Probability of a normally distributed value at or below x. The default mean is 0 and standard deviation is 1.<br>
  `ncdf(1.96)` → `0.975002104852`
- **`ninv`** Find the value at a given cumulative probability. Pass a fraction between 0 and 1.<br>
  `ninv(0.975)` → `1.95996398454`

<a id="matrix"></a>

## Matrices, vectors and arrays

One pair of brackets makes a vector. To build a matrix, enclose each row in its own brackets and use the same number of values per row. For matrix multiplication the first matrix’s column count must equal the second matrix’s row count.

- **`matmul`** Multiply rows by columns. Two vectors instead give one dot product. For example, matmul([1,2,3],[4,5,6]) gives 32.<br>
  `matmul([[1,2],[3,4]],[[5,6],[7,8]])` → `[[19, 22], [43, 50]]`
- **`matadd`** Matrix addition.<br>
  `matadd([[1,2]],[[3,4]])` → `[[4, 6]]`
- **`matsub`** Matrix subtraction.<br>
  `matsub([[4,3]],[[1,2]])` → `[[3, 1]]`
- **`trans`** Transpose a matrix by exchanging rows and columns.<br>
  `trans([[1,2],[3,4]])` → `[[1, 3], [2, 4]]`
- **`det`** Determinant of a square matrix. A zero determinant means the matrix has no inverse.<br>
  `det([[1,2],[3,4]])` → `-2`
- **`inv`** Inverse of a square matrix. Multiplying by the original gives the identity.<br>
  `inv([[2,0],[0,4]])` → `[[0.5, 0], [0, 0.25]]`
- **`dot`** Vector dot product.<br>
  `dot([1,2],[3,4])` → `11`
- **`cross`** Vector perpendicular to two three-dimensional inputs. Reversing their order reverses its direction.<br>
  `cross([1,0,0],[0,1,0])` → `[0, 0, 1]`
- **`norm`** Length of a vector or norm of a matrix.<br>
  `norm([3,4])` → `5`
- **`rank`** Count the independent rows or columns.<br>
  `rank([[1,2],[2,4]])` → `1`
- **`trace`** Matrix trace, sum of the diagonal.<br>
  `trace([[1,2],[3,4]])` → `5`
- **`solve`** Solve Ax = b. Give the coefficients as rows of A and the target values as b.<br>
  `solve([[2,0],[0,3]],[4,9])` → `[2, 3]`
- **`eye`** Create a square identity matrix with ones down the diagonal.<br>
  `eye(3)` → `[[1, 0, 0], [0, 1, 0], [0, 0, 1]]`
- **`zeros`** Zero-filled matrix.<br>
  `zeros(2,3)` → `[[0, 0, 0], [0, 0, 0]]`
- **`ones`** One-filled matrix.<br>
  `ones(2,3)` → `[[1, 1, 1], [1, 1, 1]]`
- **`diag`** Extract a matrix diagonal or make a diagonal matrix.<br>
  `diag([1,2,3])` → `[[1, 0, 0], [0, 2, 0], [0, 0, 3]]`
- **`shape`** Array dimensions.<br>
  `shape([[1,2],[3,4]])` → `[2, 2]`
- **`hadam`** Hadamard product, multiply element by element.<br>
  `hadam([2,3],[4,5])` → `[8, 15]`
- **`pinv`** Moore–Penrose pseudoinverse. Useful for least-squares problems and matrices with dependent rows.<br>
  `pinv([[1,2],[2,4]])` → `[[0.04, 0.08], [0.08, 0.16]]`
- **`eigval`** Find the factors by which a square matrix scales its eigenvectors.<br>
  `eigval([[2,1],[1,2]])` → `[1, 3]`
- **`eigvec`** Each column is an eigenvector. Match columns in order with eigval for the same matrix.<br>
  `eigvec([[2,1],[1,2]])` → `[[0.707106781187, 0.707106781187], [-0.707106781187, 0.707106781187]]`
- **`unit`** Scale a nonzero vector to length 1 while keeping its direction.<br>
  `unit([3,4])` → `[0.6, 0.8]`
- **`dist`** Straight-line distance between two points.<br>
  `dist([0,0],[3,4])` → `5`
- **`cosim`** Cosine of the angle between vectors. Equal directions give 1 and perpendicular vectors give 0.<br>
  `cosim([1,0],[1,1])` → `0.707106781187`
- **`outer`** Multiply every element of the first vector by every element of the second to form a matrix.<br>
  `outer([1,2],[3,4])` → `[[3, 4], [6, 8]]`
- **`svd`** Return the singular values in descending order. These measure how much a matrix stretches along its principal directions.<br>
  `svd([[3,0],[0,2]])` → `[3, 2]`
- **`rshape`** Rearrange values in row order. The new dimensions must use every element exactly once.<br>
  `rshape([1,2,3,4],2,2)` → `[[1, 2], [3, 4]]`
- **`flat`** Flatten an array into a vector.<br>
  `flat([[1,2],[3,4]])` → `[1, 2, 3, 4]`
- **`sort`** Sort array values in ascending order.<br>
  `sort(3,1,2)` → `[1, 2, 3]`
- **`unique`** Unique elements in first-seen order.<br>
  `unique(2,1,2)` → `[2, 1]`
- **`cumsum`** Cumulative sum.<br>
  `cumsum([2,4,6])` → `[2, 6, 12]`
- **`diff`** Consecutive differences.<br>
  `diff([2,5,9])` → `[3, 4]`

<a id="learning"></a>

## AI and machine learning

Try activations on one number or a list. For loss and classification functions, pass the actual values first and predictions second. Use 1 for a positive label and 0 for a negative label. Probabilities and class labels have different meanings.

- **`sigm`** Logistic sigmoid. Maps each score into the interval between 0 and 1.<br>
  `sigm(0)` → `0.5`
- **`relu`** Rectified linear unit. Replace negative values with zero.<br>
  `relu([-2,0,3])` → `[0, 0, 3]`
- **`smax`** Softmax converts a vector of scores to probabilities that sum to 1.<br>
  `smax([1,2,3])` → `[0.0900305731704, 0.244728471055, 0.665240955775]`
- **`gelu`** Gaussian error linear unit. Weight each input by the standard normal cumulative probability at that input.<br>
  `gelu(1)` → `0.841344746069`
- **`silu`** Sigmoid linear unit, also called Swish. Multiply the input by its sigmoid.<br>
  `silu(1)` → `0.73105857863`
- **`lrelu`** Leaky ReLU. The second argument sets the slope for negative inputs.<br>
  `lrelu(-2,0.1)` → `-0.2`
- **`argmax`** One-based index of the first largest value.<br>
  `argmax([2,8,3])` → `2`
- **`argmin`** One-based index of the first smallest value.<br>
  `argmin([2,8,3])` → `1`
- **`mse`** Mean squared error. Squaring gives larger mistakes more weight.<br>
  `mse([1,2],[1,4])` → `2`
- **`rmse`** Root mean squared error, expressed in the original units.<br>
  `rmse([1,2],[1,4])` → `1.41421356237`
- **`mae`** Mean absolute error. Average the sizes of the differences without their signs.<br>
  `mae([1,2],[1,4])` → `1`
- **`xent`** Cross-entropy loss between a target distribution and predicted probabilities.<br>
  `xent([1,0],[0.9,0.1])` → `0.105360515658`
- **`bce`** Binary cross-entropy. Compare binary targets with predicted probabilities for each outcome.<br>
  `bce([1,0],[0.9,0.1])` → `0.105360515658`
- **`logsm`** Log probabilities from softmax, computed directly for numerical stability.<br>
  `logsm([1,2,3])` → `[-2.40760596444, -1.40760596444, -0.407605964444]`
- **`splus`** Softplus, a smooth alternative to ReLU that approaches zero for negative inputs.<br>
  `splus(0)` → `0.69314718056`
- **`elu`** Exponential linear unit. Preserve positive inputs and smoothly compress negative ones.<br>
  `elu(-1)` → `-0.632120558829`
- **`selu`** Scaled exponential linear unit. Applies fixed scaling to the positive and exponential branches.<br>
  `selu(-1)` → `-1.11133073781`
- **`mish`** Mish activation. Multiply the input by the hyperbolic tangent of its softplus.<br>
  `mish(1)` → `0.865098388267`
- **`step`** Step function. Return 0 for negative values and 1 from zero upwards.<br>
  `step([-1,0,1])` → `[0, 1, 1]`
- **`huber`** Use squared loss for small errors and linear loss for larger ones. The third argument sets the transition.<br>
  `huber([1,2],[1,5],1)` → `1.25`
- **`entr`** Shannon entropy in natural units. Measures the uncertainty of a probability distribution.<br>
  `entr([0.5,0.5])` → `0.69314718056`
- **`kldiv`** Kullback–Leibler divergence. Compare the first probability distribution with the second. Order matters.<br>
  `kldiv([0.5,0.5],[0.4,0.6])` → `0.0204109972601`
- **`lse`** Logarithm of a sum of exponentials, evaluated without forming very large intermediate values.<br>
  `lse([1,2,3])` → `3.40760596444`
- **`acc`** Fraction of predictions that match their labels.<br>
  `acc([1,0],[1,1])` → `0.5`
- **`prec`** Of the items predicted positive, the fraction that really are positive.<br>
  `prec([1,0],[1,1])` → `0.5`
- **`recall`** Of the actual positives, the fraction found by the predictions.<br>
  `recall([1,1],[1,0])` → `0.5`
- **`f1`** Harmonic mean of precision and recall.<br>
  `f1([1,0,1],[1,1,1])` → `0.8`
- **`stdize`** Subtract the mean and divide by the population standard deviation to obtain z-scores.<br>
  `stdize([2,4,6])` → `[-1.22474487139, 0, 1.22474487139]`
- **`spec`** Share of actual negatives predicted correctly. Pass actual labels first, then predictions. Returns 0 if there are no negatives.<br>
  `spec([0,0,1],[0,1,1])` → `0.5`
- **`balacc`** Average the recall of each class present in the actual labels. This gives a rare class the same weight as a common one.<br>
  `balacc([0,0,1],[0,1,1])` → `0.75`
- **`fbeta`** Choose a positive beta as the third argument. Values above 1 favour recall, values below 1 favour precision. Omit beta for the F1 score.<br>
  `fbeta([1,0,1],[1,1,1],2)` → `0.909090909091`
- **`mcc`** Compare actual and predicted binary labels. A score of 1 means perfect agreement and −1 means opposite predictions. Constant labels or predictions give 0.<br>
  `mcc([1,0,1,0],[0,1,0,1])` → `-1`

<a id="signal"></a>

## Numerical methods and signal processing

Interpolation estimates values between samples. For interp, give increasing x positions followed by matching y values and the position to estimate. For signal processing, pass samples in time order. Frequency results can contain complex numbers.

- **`clamp`** Clamp a value within bounds.<br>
  `clamp(12,0,10)` → `10`
- **`lerp`** Move a fraction of the way from the first endpoint to the second.<br>
  `lerp(10,20,0.25)` → `12.5`
- **`remap`** Map a value from one interval to another. Give both old endpoints followed by both new endpoints.<br>
  `remap(5,0,10,0,100)` → `50`
- **`interp`** Estimate y at the last argument using straight lines between corresponding x and y samples.<br>
  `interp([0,2,4],[1,5,9],3)` → `7`
- **`wrap`** Wrap around a repeating interval. The upper bound returns to the lower bound.<br>
  `wrap(370,0,360)` → `10`
- **`ilerp`** Find the fraction of the interval reached by a value. Halfway gives 0.5.<br>
  `ilerp(10,20,15)` → `0.5`
- **`sstep`** Smoothstep interpolation from 0 to 1 with flat slopes at both ends.<br>
  `sstep(0,1,0.25)` → `0.15625`
- **`sat`** Saturation, clamp between 0 and 1.<br>
  `sat(1.2)` → `1`
- **`fft`** Transform a sequence of samples into frequency bins. The first bin represents the constant component.<br>
  `fft([1,0,-1,0])` → `[0, 2, 0, 2]`
- **`ifft`** Turn frequency bins back into samples. Pass the complex FFT values to preserve phase.<br>
  `ifft([0,2,0,2])` → `[1, 0, -1, 0]`
- **`conv`** Full linear convolution. Slide a filter over a sequence to combine neighboring samples.<br>
  `conv([1,2,3],[1,1])` → `[1, 3, 5, 3]`
- **`xcorr`** Compare two sequences at different offsets. Peaks indicate strong alignment.<br>
  `xcorr([1,2,3],[1,2])` → `[2, 5, 8, 3]`
- **`acorr`** Compare a signal with shifted copies of itself to find repeated patterns.<br>
  `acorr([1,2,3])` → `[3, 8, 14, 8, 3]`
- **`mag`** Magnitude of each real or complex value.<br>
  `mag(3+4i)` → `5`
- **`power`** Mean squared magnitude, the average energy per sample.<br>
  `power([1,-2,3])` → `4.66666666667`
- **`energy`** Sum of the squared magnitudes of all samples.<br>
  `energy([1,-2,3])` → `14`
- **`db`** Convert an amplitude relative to a reference into decibels. A tenfold ratio gives 20 dB.<br>
  `db(10,1)` → `20`
- **`hann`** Hann window. Taper the ends of a sample block towards zero before taking an FFT.<br>
  `hann(5)` → `[0, 0.5, 1, 0.5, 0]`
- **`hamm`** Hamming window. Reduce spectral leakage while keeping small nonzero endpoints.<br>
  `hamm(5)` → `[0.08, 0.54, 1, 0.54, 0.08]`
- **`black`** Blackman window. Apply a stronger taper to reduce distant sidelobes in the spectrum.<br>
  `black(5)` → `[0, 0.34, 1, 0.34, 0]`
- **`phase`** Get the angle of each value in radians or degrees, following RAD or DEG. Try phase(fft([1,0,-1,0])) to read the angles of frequency bins.<br>
  `phase(i)` → `1.57079632679`
- **`sinc`** Calculate sin(πx)/(πx), with a value of 1 at zero. The first zeros are at −1 and 1. The angle mode does not change this function.<br>
  `sinc([0,0.5,1])` → `[1, 0.636619772368, 0]`
- **`crest`** Divide peak magnitude by root mean square magnitude. Larger values mean sharper peaks. Include at least one nonzero sample.<br>
  `crest([0,2,0,0])` → `2`
- **`zcr`** Count sign changes and divide by the number of adjacent pairs. Zero counts as nonnegative. Supply at least two real samples.<br>
  `zcr([-1,1,1,-1,1])` → `0.75`

<a id="typed"></a>

## More functions to type

Type these names directly in the expression field. Built-in function names ignore case. Use the exact punctuation and quotes shown in each example.

- **`atan2`** Angle of the point (x,y) from the positive x axis. Pass y first, then x.<br>
  `atan2(1,1)` → `0.785398163397`
- **`asinh`** Inverse hyperbolic sine.<br>
  `asinh(1)` → `0.88137358702`
- **`acosh`** Inverse hyperbolic cosine.<br>
  `acosh(1)` → `0`
- **`atanh`** Inverse hyperbolic tangent.<br>
  `atanh(0.5)` → `0.549306144334`
- **`cbrt`** Real cube root, including for negative inputs.<br>
  `cbrt(-8)` → `-2`
- **`pow`** Raise a base to an exponent, like the ^ operator.<br>
  `pow(2,5)` → `32`
- **`log10`** Base 10 logarithm, also available as log.<br>
  `log10(1000)` → `3`
- **`sign`** Return −1, 0 or 1 for a negative, zero or positive real number.<br>
  `sign(-5)` → `-1`
- **`fix`** Drop the fractional part towards zero.<br>
  `fix(-3.8)` → `-3`
- **`factorial`** Product of the whole numbers from 1 to the input. Equivalent to !.<br>
  `factorial(4)` → `24`
- **`hypot`** Length of the hypotenuse given the other two sides.<br>
  `hypot(3,4)` → `5`
- **`re`** Real part of a complex number.<br>
  `re(3+4i)` → `3`
- **`im`** Imaginary coefficient of a complex number.<br>
  `im(3+4i)` → `4`
- **`conj`** Complex conjugate. Reverse the sign of the imaginary part.<br>
  `conj(3+4i)` → `3 - 4i`
- **`arg`** Angle of a complex number in radians.<br>
  `arg(1+i)` → `0.785398163397`
- **`complex`** Construct a complex value from its real and imaginary parts.<br>
  `complex(3,4)` → `3 + 4i`
- **`unit`** Attach a measurement unit to a number. With a vector argument, unit normalizes the vector.<br>
  `unit(5,"cm")` → `5 cm`
- **`number`** Convert a quantity and return only the numeric value in the chosen unit.<br>
  `number(2 m,"cm")` → `200`
- **`std`** Sample standard deviation. Use stddev for a population.<br>
  `std(2,4,6)` → `2`
- **`variance`** Sample variance. Use var for a population.<br>
  `variance(2,4,6)` → `4`
- **`transpose`** Exchange matrix rows and columns, like trans.<br>
  `transpose([[1,2]])` → `[[1], [2]]`
- **`size`** Return dimensions in row and column order.<br>
  `size([[1,2]])` → `[1, 2]`
- **`gcd`** Greatest common divisor of integers.<br>
  `gcd(18,24)` → `6`
- **`lcm`** Least common multiple of integers.<br>
  `lcm(6,8)` → `24`
- **`random`** Draw a real value between the lower bound and the excluded upper bound.<br>
  `random(2,5)` → `2 ≤ result < 5`
- **`toupper`** Convert text to uppercase. Put toupper around a hash function to get an uppercase digest.<br>
  `toupper(sha256("abc"))` → `BA7816BF8F01CFEA414140DE5DAE2223B00361A396177A9CB410FF61F20015AD`
- **`tolower`** Convert text to lowercase, including the prefix of a hexadecimal value.<br>
  `tolower(HEX(255))` → `0xff`

<a id="aliases"></a>

## Alternate names and operators

The short Base64 and URL button labels also work as calls. With integers, the operators below use the selected bit width. Use ^ for a power and ^| for bitwise XOR.

- **`bitAnd`** Another spelling of AND.<br>
  `bitAnd(12,10)` → `8`
- **`bitOr`** Another spelling of OR.<br>
  `bitOr(12,10)` → `14`
- **`bitXor`** Another spelling of XOR.<br>
  `bitXor(12,10)` → `6`
- **`bitNot`** Another spelling of NOT.<br>
  `bitNot(0,8)` → `255`
- **`leftShift`** Another spelling of SHL.<br>
  `leftShift(3,2)` → `12`
- **`rightArithShift`** Another spelling of SHR.<br>
  `rightArithShift(-8,1)` → `-4`
- **`rightLogShift`** Another spelling of USHR.<br>
  `rightLogShift(-1,1,8)` → `127`
- **`sha3_256`** Another spelling of sha3.<br>
  `sha3_256("abc")` → `3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532`
- **`unbase64url`** Another spelling of base64urldecode.<br>
  `unbase64url("Pj4-Pz8_")` → `>>>???`
- **`base64urlencode`** Another spelling of base64url.<br>
  `base64urlencode(">>>???")` → `Pj4-Pz8_`
- **`root`** Another spelling of nthRoot.<br>
  `root(81,4)` → `3`
- **`B64ENC`** Short name for base64encode.<br>
  `B64ENC("abc")` → `YWJj`
- **`B64DEC`** Short name for base64decode.<br>
  `B64DEC("YWJj")` → `abc`
- **`B64URL`** Short name for base64url.<br>
  `B64URL(">>>???")` → `Pj4-Pz8_`
- **`UNB64U`** Short name for base64urldecode.<br>
  `UNB64U("Pj4-Pz8_")` → `>>>???`
- **`URLENC`** Short name for urlencode.<br>
  `URLENC("hello world")` → `hello%20world`
- **`URLDEC`** Short name for urldecode.<br>
  `URLDEC("hello%20world")` → `hello world`
- **`&`** Operator form of AND.<br>
  `12 & 10` → `8`
- **`|`** Operator form of OR.<br>
  `12 | 10` → `14`
- **`^|`** Operator form of XOR.<br>
  `12 ^| 10` → `6`
- **`~`** Operator form of NOT.<br>
  `~0` → `-1`
- **`<<`** Operator form of SHL.<br>
  `3 << 2` → `12`
- **`>>`** Operator form of SHR.<br>
  `-8 >> 1` → `-4`
- **`>>>`** Operator form of USHR.<br>
  `8 >>> 1` → `4`

<a id="combine"></a>

## Combine functions

A function can take the result of another call. A hash needs a single fixed input. For a numeric input, it uses the displayed number, so changing the precision can change the digest. A bare x can vary across a plot. Replace it with a value before hashing.

- **`Vector product`** Two vectors return a number. Multiply corresponding entries and add the products.<br>
  `matmul([1,2,3],[4,5,6])` → `32`
- **`Nested hash`** The dot product gives 22. Add 1 and take the sine in RAD. At the default precision the input matches sha256("-0.846220404175").<br>
  `sha256(sin(matmul([5,2,4],[2,2,2])+1))` → `a07341dc811623eb694d9af07c1f209174e31faf637f4a66e94b6841d81143fd`
- **`Text round trip`** Convert a word to hexadecimal bytes and decode it in the same expression.<br>
  `hex2ascii(ascii2hex("café"))` → `café`
