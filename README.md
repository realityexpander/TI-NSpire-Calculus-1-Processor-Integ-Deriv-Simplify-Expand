# Calc 1 Processor v14

**TI-Nspire CX II · Non-CAS · TI-BASIC**

Calc 1 Processor applies algebra and calculus rules to single-variable expressions. Symbolically evaluates derivatives, integrals, performs algebraic expansions & simplications. Without the need for CAS, ie: on NON-CAS calculators!

Enter `integ("2x*cos(x^2)","x")` to get `sin(x^2) + C`. Change the leading factor from `2x` to `x` and the answer picks up a factor of `1/2`. That pair is a quick way to see how the library handles substitution.

<img width="476" height="356" alt="image" src="https://github.com/user-attachments/assets/90693c84-0e36-4e1a-9a0a-1a7bc1046d99" />


link to conversation: https://chatgpt.com/share/6b2cb1e5-e220-83ea-bb88-b2471168768d

| I want to… | Public function | First call |
| --- | --- | --- |
| Collect like terms | [`simplify`](#simplification) | `simplify("2x+3x","x")` |
| Distribute products and powers | [`expand_`](#expansion) | `expand_("(x-2)^2","x")` |
| Differentiate | [`deriv`](#derivatives) | `deriv("sin(x^2)","x")` |
| Find an indefinite integral | [`integ`](#indefinite-integrals) | `integ("1/(1+4x^2)","x")` |
| Evaluate normalized Fresnel sine | [`fresnels_n`](#numerical-functions) | `fresnels_n(1)` |
| Evaluate unnormalized Fresnel sine | [`fresnels_un`](#numerical-functions) | `fresnels_un(1)` |
| Evaluate the imaginary error function | [`erfi`](#numerical-functions) | `erfi(1)` |

[Setup](#setup) · [Input guide](#input-guide) · [Known limitations](#known-limitations) · [Source files](#source-files)

## Setup

1. Download [calc1processor_v14.tns](./calc1processor_v14.tns). Rename your transfer copy to `calc1processor.tns` so the library name stays the same across releases.
2. Transfer the document to your calculator. Open it and check that the first Notes page says **Calc 1 Processor v14**.
3. Try a MathBox on that page or add a Calculator page **in Problem 1**. Enter `simplify("2x+3x","x")`. The expected result is `"5x"`.
4. To use the functions in other documents, save `calc1processor.tns` in **MyLib**, run **Refresh Libraries**, then use the Catalog’s library tab or the full names below.

```text
calc1processor\deriv("3x^2-2x+4","x")
calc1processor\integ("2x*cos(x^2)","x")
calc1processor\fresnels_un(1)
```

The examples below use the short names available in Problem 1. See TI’s [guide to using library objects](https://education.ti.com/html/webhelp/EG_TINspire/EN_GB/content/m_libraries/lb_using_library_objects.HTML) for the library setup and call syntax.

## Input guide

- **Symbolic calls take two strings.** Put an expression in the first pair of straight quotes and one variable letter in the second. For $y=3t^2+1$, enter `deriv("3t^2+1","t")`. Leave out `y=`.
- **Numerical calls take one real number.** Use `erfi(1)` without quotes or a variable name.
- Write `*` for multiplication, `/` for division and `^` for a power. Forms such as `2x` and `2(x-3)` also work. Group negative and fractional exponents, as in `x^(-2)` and `x^(1/2)`. Write `(6x^2)/3` to divide the whole numerator.
- Use lowercase names such as `sqrt`, `exp`, `ln`, `log`, `asin` and `atan`. Here `log` means base 10. Use **radians** when checking symbolic trig formulas.
- **Symbolic answers are text.** The tables omit the enclosing result quotes. Both `•` and `*` mean multiplication. `x^(2)` means $x^2$. A returned `+ C` represents an arbitrary constant. To evaluate a formula, enter the mathematical expression separately and choose a value for the constant.
- Check [known limitations](#known-limitations) if you get `UNSUPPORTED(...)` or an expression that looks unchanged. A few preset expressions require exact spelling and spacing.

## Simplification

Use `simplify(s,v)` to reduce arithmetic, combine matching terms and clean up factors of zero or one.

### Arithmetic and like terms

| Call | Returned text |
| --- | --- |
| `simplify("2+3*4","x")` | `14` |
| `simplify("1/2+1/3","x")` | `5/6` |
| `simplify("((x))","x")` | `x` |
| `simplify("x*0+5","x")` | `5` |
| `simplify("(x+1)*1","x")` | `x+1` |
| `simplify("x/1","x")` | `x` |
| `simplify("x^0","x")` | `1` |
| `simplify("x^1","x")` | `x` |
| `simplify("2x+3x","x")` | `5x` |
| `simplify("7x-2x+3","x")` | `5x+3` |
| `simplify("4x-4x","x")` | `0` |
| `simplify("3t+2t","t")` | `5t` |

### Coefficients, powers and function arguments

| Call | Returned text |
| --- | --- |
| `simplify("(1/2)x+(1/3)x","x")` | `(5/6)x` |
| `simplify("x*x","x")` | `x^(2)` |
| `simplify("2x*3x^2","x")` | `6x^(3)` |
| `simplify("(6x^2)/3","x")` | `2x^(2)` |
| `simplify("2x*x^2+4x^3","x")` | `6x^(3)` |
| `simplify("2x^2+3x^2-x+4-x","x")` | `5x^(2)-2x+4` |
| `simplify("sin(2x+3x)","x")` | `sin(5x)` |
| `simplify("sin(x)+sin(x)","x")` | `2*(sin(x))` |
| `simplify("cos(x)-cos(x)","x")` | `0` |
| `simplify("abs(x+x)","x")` | `abs(2x)` |
| `simplify("(x+1)*(x-1)","x")` | `(x+1)*(x-1)` |

The last product stays in factored form. Pass the same input to `expand_` to get `x^(2)-1`.

## Expansion

The trailing underscore in `expand_` is part of the name. The function distributes products and then collects terms.

### Products and fractions

| Call | Returned text |
| --- | --- |
| `expand_("2(x-3)","x")` | `2x-6` |
| `expand_("x(x+1)","x")` | `x^(2)+x` |
| `expand_("(x+1)*(x+2)","x")` | `x^(2)+3x+2` |
| `expand_("(x-1)(x+1)","x")` | `x^(2)-1` |
| `expand_("(t+2)(t-2)","t")` | `t^(2)-4` |
| `expand_("x(x+1)(x-1)","x")` | `x^(3)-x` |
| `expand_("(x+1)*(x+2)*(x+3)","x")` | `x^(3)+6x^(2)+11x+6` |
| `expand_("(x+1)-(x-1)","x")` | `2` |
| `expand_("(x-1)*(x+1)/2","x")` | `(1/2)x^(2)-1/2` |
| `expand_("(1/2)(x+1)(x-1)","x")` | `(1/2)x^(2)-1/2` |

### Powers and signs

Pay attention to the base of the power. In `-x^2` the minus sign applies after squaring. In `(-x)^2` the minus sign belongs to the base.

| Call | Returned text |
| --- | --- |
| `expand_("(x+1)^0","x")` | `1` |
| `expand_("(x+1)^1","x")` | `x+1` |
| `expand_("(x-2)^2","x")` | `x^(2)-4x+4` |
| `expand_("(2x-3)^3","x")` | `8x^(3)-36x^(2)+54x-27` |
| `expand_("(x+1)^2-(x-1)^2","x")` | `4x` |
| `expand_("-(x+1)^2","x")` | `-1-x^(2)-2x` |
| `expand_("-x^2","x")` | `-x^(2)` |
| `expand_("(-x)^2","x")` | `x^(2)` |
| `expand_("(x+1)^6","x")` | `x^(6)+6x^(5)+15x^(4)+20x^(3)+15x^(2)+6x+1` |

## Derivatives

Use `deriv(s,v)` to find the derivative with respect to `v`. The output often preserves the factors used by a rule, which makes it easier to check how the answer was formed.

### Powers, constants and sums

| Call | Returned text |
| --- | --- |
| `deriv("7","x")` | `0` |
| `deriv("x","x")` | `1` |
| `deriv("2x^2","x")` | `4x` |
| `deriv("x^5","x")` | `5x^(4)` |
| `deriv("(1/2)x^3","x")` | `(3/2)x^(2)` |
| `deriv("x^(-2)","x")` | `(-2)x^(-3)` |
| `deriv("x^(1/2)","x")` | `(1/2)x^(-1/2)` |
| `deriv("-x^3","x")` | `(-3)x^(2)` |
| `deriv("4-x^2","x")` | `-(2x)` |
| `deriv("3x^2-2x+4","x")` | `6x-(2)` |
| `deriv("(x^2)/2","x")` | `x` |
| `deriv("2 * t^2 + 3t","t")` | `4t+3` |

### Product, quotient and chain rules

| Call | Returned text |
| --- | --- |
| `deriv("x*sin(x)","x")` | `(1)*(sin(x))+(x)*(cos(x))` |
| `deriv("x/(x+1)","x")` | `((1)*(x+1)-(x)*(1))/(x+1)^(2)` |
| `deriv("(x+1)^3","x")` | `3*(x+1)^(2)` |
| `deriv("(2x+1)^3","x")` | `3*(2*x+1)^(2)*(2)` |
| `deriv("(x^2+1)^2","x")` | `2*(x^2+1)*(2x)` |
| `deriv("sin(x^2)","x")` | `cos(x^2)*(2x)` |
| `deriv("cos(3x+1)","x")` | `-sin(3*x+1)*(3)` |
| `deriv("3sin(x)","x")` | `3*cos(x)` |
| `deriv("(sin(x)+x)^2","x")` | `2*(sin(x)+x)*(cos(x)+1)` |
| `deriv("sqrt(3x+1)","x")` | `(3)/(2*sqrt(3*x+1))` |

For `sin(x^2)` the outer derivative supplies `cos(x^2)` and the inner derivative supplies `2x`. For `x*sin(x)` the two terms come from differentiating one factor at a time.

### Trig, inverse trig and hyperbolic functions

| Call | Returned text |
| --- | --- |
| `deriv("sin(x)","x")` | `cos(x)` |
| `deriv("cos(x)","x")` | `-sin(x)` |
| `deriv("tan(x)","x")` | `sec(x)^(2)` |
| `deriv("cot(x)","x")` | `-csc(x)^(2)` |
| `deriv("sec(x)","x")` | `sec(x)*tan(x)` |
| `deriv("csc(x)","x")` | `-csc(x)*cot(x)` |
| `deriv("asin(x)","x")` | `1/sqrt(1-(x)^(2))` |
| `deriv("acos(x)","x")` | `-1/sqrt(1-(x)^(2))` |
| `deriv("atan(x)","x")` | `1/(1+(x)^(2))` |
| `deriv("sinh(x)","x")` | `cosh(x)` |
| `deriv("cosh(x)","x")` | `sinh(x)` |
| `deriv("tanh(x)","x")` | `sech(x)^(2)` |

### Roots, exponentials and logs

| Call | Returned text |
| --- | --- |
| `deriv("sqrt(x)","x")` | `1/(2*sqrt(x))` |
| `deriv("exp(x)","x")` | `exp(x)` |
| `deriv("e^x","x")` | `e^x` |
| `deriv("e^(3x)","x")` | `(e^(3*x))*(3)` |
| `deriv("2^x","x")` | `(2^x)*ln(2)` |
| `deriv("3^(2x)","x")` | `(3^(2*x))*ln(3)*(2)` |
| `deriv("ln(x)","x")` | `1/(x)` |
| `deriv("ln(2x+1)","x")` | `(2)/(2*x+1)` |
| `deriv("log(x)","x")` | `1/(x*ln(10))` |
| `deriv("log(2x+1)","x")` | `(2)/((2*x+1)*ln(10))` |
| `deriv("x^x","x")` | `(x^x)*((1)*ln(abs(x))+(x)*(1)/(x))` |

For `x^x` use the real interval $x>0$. On that interval the result simplifies to $x^x(\ln x+1)$.

### Two exact derivative presets

| Call | Returned text |
| --- | --- |
| `deriv("abs(x)","x")` | `x/abs(x)` |
| `deriv("floor(x)","x")` | `0 for nonintegers, undefined at integers` |

The first formula is valid only for $x\ne0$. The second answer describes the jumps of the floor function in words. Both presets require the exact input shown.

## Indefinite integrals

Use `integ(s,v)` for one antiderivative plus a constant. To check an answer, differentiate its variable part and compare it with the original integrand on the same interval.

### Powers, roots and linear arguments

| Call | Returned text |
| --- | --- |
| `integ("0","x")` | `0 + C` |
| `integ("5","x")` | `5x + C` |
| `integ("x","x")` | `(1/2)x^(2) + C` |
| `integ("(1/2)x","x")` | `(1/4)x^(2) + C` |
| `integ("2x^2","x")` | `(2/3)x^(3) + C` |
| `integ("t^3","t")` | `(1/4)t^(4) + C` |
| `integ("x^(-2)","x")` | `-x^(-1) + C` |
| `integ("x^(1/2)","x")` | `(2/3)x^(3/2) + C` |
| `integ("sqrt(x)","x")` | `(2/3)*x^(3/2) + C` |
| `integ("1/sqrt(x)","x")` | `2*x^(1/2) + C` |
| `integ("(x^3)/2","x")` | `(1/8)x^(4) + C` |
| `integ("x^2+2x-4","x")` | `(1/3)x^(3)+x^(2)-(4x) + C` |
| `integ("(3x+1)^2","x")` | `(1/9)*(3*x+1)^(3) + C` |
| `integ("1/sqrt(3x+1)","x")` | `(2/3)*(3*x+1)^(1/2) + C` |

### Reciprocals and logarithmic derivatives

Look for a numerator proportional to the derivative of the denominator. For example, the derivative of $x^2+1$ is $2x$, so changing the numerator from $2x$ to $x$ halves the result.

| Call | Returned text |
| --- | --- |
| `integ("x^(-1)","x")` | `ln(abs(x)) + C` |
| `integ("1/x","x")` | `ln(abs(x)) + C` |
| `integ("1/(2x)","x")` | `(1/2)*ln(abs(x)) + C` |
| `integ("3/(2x)","x")` | `(3/2)*ln(abs(x)) + C` |
| `integ("1/(2x+3)","x")` | `(1/2)*ln(abs(2*x+3)) + C` |
| `integ("(2x+1)^(-1)","x")` | `(1/2)*ln(abs(2*x+1)) + C` |
| `integ("2x/(x^2+1)","x")` | `ln(abs(x^2+1)) + C` |
| `integ("x/(x^2+1)","x")` | `(1/2)*ln(abs(x^2+1)) + C` |
| `integ("(2x+1)/(x^2+x+1)","x")` | `ln(abs(x^2+x+1)) + C` |
| `integ("sin(x)/cos(x)","x")` | `-(ln(abs(cos(x)))) + C` |
| `integ("cos(x)/sin(x)","x")` | `ln(abs(sin(x))) + C` |

### Exponentials

| Call | Returned text |
| --- | --- |
| `integ("e^x","x")` | `e^x + C` |
| `integ("exp(4x)","x")` | `(1/4)*exp(4*x) + C` |
| `integ("e^(3x)","x")` | `(1/3)*e^(3*x) + C` |
| `integ("2^x","x")` | `(2^x)/((1)*ln(2)) + C` |
| `integ("3^(2x)","x")` | `(3^(2*x))/((2)*ln(3)) + C` |

### Trig functions and standard products

| Call | Returned text |
| --- | --- |
| `integ("sin(x)","x")` | `-(cos(x)) + C` |
| `integ("cos(x)","x")` | `sin(x) + C` |
| `integ("sin(2x)","x")` | `(-1/2)*cos(2*x) + C` |
| `integ("cos(3x+1)","x")` | `(1/3)*sin(3*x+1) + C` |
| `integ("4cos(x)","x")` | `4*sin(x) + C` |
| `integ("tan(x)","x")` | `-(ln(abs(cos(x)))) + C` |
| `integ("cot(x)","x")` | `ln(abs(sin(x))) + C` |
| `integ("sec(x)","x")` | `ln(abs(sec(x)+tan(x))) + C` |
| `integ("csc(x)","x")` | `-(ln(abs(csc(x)+cot(x)))) + C` |
| `integ("sec(x)^2","x")` | `tan(x) + C` |
| `integ("sec(2x)^2","x")` | `(1/2)*tan(2*x) + C` |
| `integ("csc(x)^2","x")` | `-(cot(x)) + C` |
| `integ("sec(x)*tan(x)","x")` | `sec(x) + C` |
| `integ("tan(x)*sec(x)","x")` | `sec(x) + C` |
| `integ("csc(x)*cot(x)","x")` | `-(csc(x)) + C` |

### Double angles and power reduction

The product identity here is $\sin u\cos u=\frac{1}{2}\sin(2u)$. The square rules use $\sin^2 u=(1-\cos(2u))/2$ and $\cos^2 u=(1+\cos(2u))/2$. Use the same linear angle in both factors.

| Call | Returned text |
| --- | --- |
| `integ("sin(x)*cos(x)","x")` | `(-1/4)*cos(2*x) + C` |
| `integ("cos(3x)*sin(3x)","x")` | `(-1/12)*cos(6*x) + C` |
| `integ("sin(x)^2","x")` | `(1/2)x-(1/4)*sin(2*x) + C` |
| `integ("cos(2x)^2","x")` | `(1/2)x+(1/8)*sin(4*x) + C` |
| `integ("sin(2x+1)^2","x")` | `(1/2)x-(1/8)*sin(2*(2*x+1)) + C` |
| `integ("cos(t)^2","t")` | `(1/2)t+(1/4)*sin(2*t) + C` |

### Inverse trig patterns

Read $4x^2$ as $(2x)^2$ and $9x^2$ as $(3x)^2$. The reciprocal of the inner slope appears in front of the answer.

| Call | Returned text |
| --- | --- |
| `integ("1/(1+x^2)","x")` | `atan(x) + C` |
| `integ("1/(1+4x^2)","x")` | `(1/2)*atan(2*x) + C` |
| `integ("1/(1+(2x)^2)","x")` | `(1/2)*atan(2*x) + C` |
| `integ("1/(1+(x/2)^2)","x")` | `2*atan(x/2) + C` |
| `integ("1/(1+(3x-1)^2)","x")` | `(1/3)*atan(3*x-1) + C` |
| `integ("1/sqrt(1-x^2)","x")` | `asin(x) + C` |
| `integ("1/sqrt(1-9x^2)","x")` | `(1/3)*asin(3*x) + C` |
| `integ("1/sqrt(1-(3x)^2)","x")` | `(1/3)*asin(3*x) + C` |
| `integ("1/sqrt(1-25x^2)","x")` | `(1/5)*asin(5*x) + C` |

### Substitution with a matching factor

For `2x*cos(x^2)` choose $u=x^2$, so $du=2x\,dx$. For `x*cos(x^2)` the factor is only half of $du$. The first three calls show the effect of that scale factor and the order of the factors.

| Call | Returned text |
| --- | --- |
| `integ("2x*cos(x^2)","x")` | `sin(x^2) + C` |
| `integ("x*cos(x^2)","x")` | `(1/2)*sin(x^2) + C` |
| `integ("cos(x^2)*x","x")` | `(1/2)*sin(x^2) + C` |
| `integ("2x*sin(x^2)","x")` | `-cos(x^2) + C` |
| `integ("2x*exp(x^2)","x")` | `exp(x^2) + C` |
| `integ("2x*(x^2+1)^3","x")` | `(1/4)*(x^2+1)^(4) + C` |
| `integ("2x*(x^2+1)^(-1)","x")` | `ln(abs(x^2+1)) + C` |
| `integ("2x*sqrt(x^2+1)","x")` | `(2/3)*(x^2+1)^(3/2) + C` |
| `integ("2x/sqrt(x^2+1)","x")` | `2*(x^2+1)^(1/2) + C` |
| `integ("2x/(x^2+1)^2","x")` | `-((x^2+1)^(-1)) + C` |
| `integ("2x*tan(x^2)","x")` | `-ln(abs(cos(x^2))) + C` |
| `integ("2x*cot(x^2)","x")` | `ln(abs(sin(x^2))) + C` |
| `integ("2x*sec(x^2)","x")` | `ln(abs(sec(x^2)+tan(x^2))) + C` |
| `integ("2x*csc(x^2)","x")` | `-ln(abs(csc(x^2)+cot(x^2))) + C` |

### Polynomial products

When substitution fails, `integ` can multiply two short polynomials and integrate the resulting terms. The [distribution limits](#distribution-limits) apply to the factors before multiplication.

| Call | Returned text |
| --- | --- |
| `integ("x*(x+1)","x")` | `(1/3)x^(3)+(1/2)x^(2) + C` |
| `integ("(x+1)*(x-1)","x")` | `(1/3)x^(3)-x + C` |
| `integ("x^2*(x+2)","x")` | `(1/4)x^(4)+(2/3)x^(3) + C` |
| `integ("(x^2+1)*(1-x^2)","x")` | `-(1/5)x^(5)+x + C` |
| `integ("(x^2-x+1)*(3x-5)","x")` | `(3/4)x^(4)-(8/3)x^(3)+4x^(2)-5x + C` |
| `integ("x*(x^2-1)","x")` | `(1/4)x^(4)-(1/2)x^(2) + C` |
| `integ("x*(x^3+x^2+x+5)","x")` | `(1/5)x^(5)+(1/4)x^(4)+(1/3)x^(3)+(5/2)x^(2) + C` |
| `integ("x^8+x","x")` | `(1/9)x^(9)+(1/2)x^(2) + C` |

### Exact integral presets

These seven formulas are selected **before** the library removes spaces. Copy the first argument exactly and use `"x"` as the second argument. The logarithm examples require $x>0$, and the reciprocal square requires $x\ne0$.

| Call | Returned text |
| --- | --- |
| `integ("ln(x)","x")` | `x•ln(x)-x+C` |
| `integ("x*ln(x)","x")` | `(1/2)•x^(2)•ln(x)-(1/4)•x^(2)+C` |
| `integ("sin(x)+ln(x)","x")` | `-cos(x)+x•ln(x)-x+C` |
| `integ("1/(x^2)","x")` | `-1/x+C` |
| `integ("x*exp(x)","x")` | `(x-1)•exp(x)+C` |
| `integ("sin(x^2)","x")` | `fresnels_un(x) + C` |
| `integ("exp(x^2)","x")` | `(√(π)/2)*erfi(x) + C` |

The last two results name numerical functions. The next section shows how to evaluate them at a specific endpoint.

## Numerical functions

These three functions use numerical integration from zero to a real endpoint. Each returns a number. The two Fresnel functions adjust the sine argument for the document’s angle mode.

| Function | Definition | When to use it |
| --- | --- | --- |
| `fresnels_n(x)` | $\displaystyle\int_0^x\sin\left(\frac{\pi}{2}t^2\right)\,dt$ | Compare with a normalized Fresnel $S(x)$ table. |
| `fresnels_un(x)` | $\displaystyle\int_0^x\sin(t^2)\,dt$ | Evaluate the signed area under $\sin(t^2)$ directly. |
| `erfi(x)` | $\displaystyle\frac{2}{\sqrt{\pi}}\int_0^x e^{t^2}\,dt$ | Evaluate an antiderivative of $e^{x^2}$ after applying the scale factor below. |

### Numerical examples

Values are rounded to eight decimal places. The calculator may show fewer digits. Each integrand is even, so reversing the sign of the endpoint reverses the sign of the result.

| Normalized Fresnel sine | Unnormalized Fresnel sine | Imaginary error function |
| --- | --- | --- |
| `fresnels_n(-1)` → -0.43825915 | `fresnels_un(-1)` → -0.31026830 | `erfi(-1)` → -1.65042576 |
| `fresnels_n(0)` → 0.00000000 | `fresnels_un(0)` → 0.00000000 | `erfi(0)` → 0.00000000 |
| `fresnels_n(0.5)` → 0.06473243 | `fresnels_un(0.5)` → 0.04148102 | `erfi(0.5)` → 0.61495209 |
| `fresnels_n(1)` → 0.43825915 | `fresnels_un(1)` → 0.31026830 | `erfi(1)` → 1.65042576 |
| `fresnels_n(2)` → 0.34341568 | `fresnels_un(2)` → 0.80477649 | `erfi(2)` → 18.56480241 |
| `fresnels_n(3)` → 0.49631300 | `fresnels_un(3)` → 0.77356253 | `erfi(3)` → 1629.99462260 |

### From a symbolic formula to a definite integral

**Example 1.** To find $\int_0^1\sin(t^2)\,dt$, enter `fresnels_un(1)`. The result is approximately **0.31026830**. Using `fresnels_n(1)` instead would include a factor of $\pi/2$ in the sine argument and give **0.43825915**.

**Example 2.** To find $\int_1^2\sin(t^2)\,dt$, enter `fresnels_un(2)-fresnels_un(1)`. The result is approximately **0.49450819**. Subtracting the endpoint values cancels the integration constant.

**Example 3.** To find $\int_0^1 e^{t^2}\,dt$, enter `(√(π)/2)*erfi(1)` using the calculator’s square-root and π symbols. The result is approximately **1.46265175**. The factor $\sqrt{\pi}/2$ cancels the normalization in `erfi`.

## Known limitations

The library uses a finite set of rules for single-variable expressions. It does not solve equations, infer parameter assumptions, return a full domain, or perform general-purpose symbolic algebra. A successful result still needs a domain check.

### Unchanged or partially simplified results

| Call | Returned text |
| --- | --- |
| `simplify("sqrt(x^2)","x")` | `sqrt(x^(2))` |
| `simplify("(x^2)^3","x")` | `(x^(2))^(3)` |
| `simplify("(x^2-1)/(x-1)","x")` | `(x^(2)-1)/(x-1)` |
| `simplify("1/x+1/(x+1)","x")` | `(1)/(x)+(1)/(x+1)` |
| `simplify("sin(x)^2+cos(x)^2","x")` | `(sin(x))^(2)+(cos(x))^(2)` |
| `simplify("x^2*x^(-2)","x")` | `1` |

- For real $x$, $\sqrt{x^2}=|x|$. The simplifier leaves the root in place. It also leaves nested powers such as $(x^2)^3$ separate.
- Factoring $x^2-1$ by hand gives $x+1$ after cancellation with $x-1$. Keep the restriction $x\ne1$.
- There is no general common-denominator step or trig identity solver. The displayed sum of sine and cosine squares is mathematically 1.
- **Cancellation can hide a restriction.** The final result `1` is valid only for $x\ne0$ because the original contains $x^{-2}$.

### Expansion boundaries

| Call | Returned text |
| --- | --- |
| `expand_("(x+1)^7","x")` | `(x+1)^(7)` |
| `expand_("sin((x+1)^2)","x")` | `sin((x+1)^(2))` |
| `expand_("(x+2)^(-1)","x")` | `(x+2)^(-1)` |

Expansion of a parenthesized sum covers whole powers from 0 through 6. The expander leaves negative powers and powers inside functions alone. To expand the argument of `sin((x+1)^2)`, call `expand_("(x+1)^2","x")` separately.

### Unsupported patterns and exact spelling

`UNSUPPORTED(...)` means the rules did not find a match. The text inside the parentheses may contain inserted multiplication signs or omit spaces. Some of these integrals have elementary solutions.

| Call | Returned text |
| --- | --- |
| `deriv("abs(2x)","x")` | `UNSUPPORTED(abs(2*x))` |
| `deriv("abs(t)","t")` | `UNSUPPORTED(abs(t))` |

| Call | Returned text |
| --- | --- |
| `integ("x*sin(x)","x")` | `UNSUPPORTED(x*sin(x))` |
| `integ("x^2*exp(x)","x")` | `UNSUPPORTED(x^2*exp(x))` |
| `integ("1/(x^2-1)","x")` | `UNSUPPORTED(1/(x^2-1))` |
| `integ("cos(x^2)","x")` | `UNSUPPORTED(cos(x^2))` |
| `integ("sinh(x)","x")` | `UNSUPPORTED(sinh(x))` |
| `integ("ln(t)","t")` | `UNSUPPORTED(ln(t))` |
| `integ("x * exp(x)","x")` | `UNSUPPORTED(x*exp(x))` |

- The absolute-value shortcut recognizes `deriv("abs(x)","x")`. For $|2x|$, differentiate the two branches separately. The slope is $-2$ for $x<0$ and $2$ for $x>0$, with no derivative at zero.
- There is no general integration-by-parts routine. For `x*sin(x)`, integration by parts gives $-x\cos x+\sin x+C$. The preset for `x*exp(x)` does not extend to `x^2*exp(x)`.
- General partial fractions are outside this library. Rewrite $1/(x^2-1)$ as $\frac{1}{2}/(x-1)-\frac{1}{2}/(x+1)$ and integrate the two terms separately. Exclude $x=\pm1$.
- The Fresnel sine preset covers `sin(x^2)`. The corresponding cosine integral needs a different special function. Hyperbolic derivative support also does not imply hyperbolic integration support.
- For the final two examples try `integ("ln(x)","x")` and `integ("x*exp(x)","x")`. The variable and spaces matter for these presets.

### Distribution limits

The polynomial fallback in `integ` accepts **two factors**, **at most four signed terms per factor**, and **whole powers 0–6 per term**. These limits apply to this step only. The separate `expand_` command can handle some longer products.

| Call | Returned text |
| --- | --- |
| `integ("x*(x+1)*(x-1)","x")` | `UNSUPPORTED(x*(x+1)*(x-1))` |
| `integ("x*(x^3+x^2+x+2+3)","x")` | `UNSUPPORTED(x*(x^3+x^2+x+2+3))` |
| `integ("x*(x^7+1)","x")` | `UNSUPPORTED(x*(x^7+1))` |

| Obstacle | Rewrite to try | Why it works |
| --- | --- | --- |
| Three factors | `integ("x*(x^2-1)","x")` | Multiply the last two factors first. |
| Five terms in one factor | `integ("x*(x^3+x^2+x+5)","x")` | Combine `2+3` before the call. |
| Power 7 in a factor | `integ("x^8+x","x")` | Distribute by hand. The ordinary power rule handles $x^8$. |

### Inverse trig coefficients and mismatched angles

| Call | Returned text |
| --- | --- |
| `integ("1/(1+x^2/4)","x")` | `UNSUPPORTED(1/(1+x^2/4))` |
| `integ("1/(1+2x^2)","x")` | `UNSUPPORTED(1/(1+2*x^2))` |
| `integ("sin(2x)*cos(x)","x")` | `UNSUPPORTED(sin(2*x)*cos(x))` |

1. Write `integ("1/(1+(x/2)^2)","x")` to make the square explicit. The result is `2*atan(x/2) + C`.
2. Automatic recognition of a coefficient multiplying $x^2$ expects a positive perfect-square integer. For $1/(1+2x^2)$, use $u=\sqrt{2}\,x$, integrate `integ("1/(1+u^2)","u")` and restore the scale factor to get $\arctan(\sqrt{2}\,x)/\sqrt{2}+C$.
3. The product $\sin(2x)\cos(x)$ has different angles. Use the product-to-sum identity to get $(\sin(3x)+\sin(x))/2$ before calling the library.

| Call | Returned text |
| --- | --- |
| `integ("sin(3x)/2+sin(x)/2","x")` | `(-1/6)*cos(3*x)+(-1/2)*cos(x) + C` |

### Argument errors and numerical precision

| Symptom | Explanation and next step |
| --- | --- |
| `deriv("x^2")` gives error 930 | The variable is missing. Enter `deriv("x^2","x")`. |
| `integ("x","x",1)` gives error 940 | This function accepts two strings. For a definite integral evaluate a primitive at both endpoints or use the calculator’s numerical integration command. |
| `fresnels_n(4)=0.4205` is false | The reference value is rounded. Try `abs(fresnels_n(4)-0.4205)<0.0001`. |
| Fresnel values become less reliable for large inputs | The integrand oscillates faster as the endpoint grows. Check precision against a trusted reference. |
| `erfi(100)` overflows or fails | The integrand reaches $e^{10000}$. Its base-10 logarithm alone is about 4342.94. Use smaller endpoints or a numerical system with a wider range. |

Notes section 6.3 deliberately demonstrates both argument errors. Other examples in section 7 deliberately show unsupported inputs and domain restrictions.

## Source files

[calc1processor_functions_v14.zip](./calc1processor_functions_v14.zip) contains **36 UTF-8 text files** in Program Editor order. Each file contains one complete TI-BASIC definition, including the comments. The number at the beginning of each filename matches the function’s comment numbering.

- **7 public functions** use `Define LibPub`. The four symbolic functions share parsing and arithmetic helpers. The three numerical functions use `nInt`.
- **29 private helpers** use `Define LibPriv` and begin with `h_`. Keep them with the public functions when rebuilding the document.
- The packaged calculator document already includes every definition. The text files are for inspection and editing. In the `erfi` source, the calculator’s Euler constant may look like an empty box in a desktop font. Use the TI exponential constant if retyping it.

### Version 14

The filename now carries the release number, and the Notes page opens with a versioned title and a five-line function guide. All 36 definitions and 109 existing MathBoxes are unchanged from v13.

The symbolic examples were checked with a local TI-BASIC test harness. Numerical examples use independent reference values. The release has not been tested on a physical handheld.
