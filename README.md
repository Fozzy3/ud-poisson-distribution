<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Poisson Explainer: A small Windows app that teaches the Poisson distribution"></p>

A Windows desktop app that explains the Poisson distribution in a simple way: a theory screen plus one worked exercise you can change. It was made in January 2021 as coursework at Universidad Distrital Francisco José de Caldas.

> **Status:** finished in 2021. Kept as an archive; not maintained.

## What it does

- Shows a theory screen on the Poisson distribution.
- Poses an exercise: a veterinary clinic gets an average of μ patients a day; what is the chance that exactly x arrive?
- You enter μ and x; it returns the probability as a percentage, computed as e^-μ · μ^x / x!.
- Prints the procedure step by step next to the result.
- Accepts numbers only, rejects empty fields and caps x at 16.

## Stack

C# · Windows Forms · .NET Framework 4.7.2 · Visual Studio

## Run it

Untested since 2021. Windows only.

- Open `Probabilidad.sln` in Visual Studio and press F5, or
- run the compiled build that is in the repo: `Probabilidad/bin/Debug/Probabilidad.exe`.

## Structure

```
Probabilidad.sln      Visual Studio solution
Probabilidad/
  Form1.cs            start menu (exercise, theory, exit)
  Form2.cs            patient exercise and calculation
  Form3.cs            theory screen
  Validar.cs          numbers-only input check
  bin/, obj/          compiled output, committed with the source
```

## Credits

Carlos Stiven Mora Hoyos.
