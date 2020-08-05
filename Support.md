# What is this page?
This page will contain support queries that may pop up from time to time and will attempt to assist you in using this library.

# Questions
**I've imported this library into Unity, however I'm getting _Could not resolve type with token 0100000f (from typeref, class/assembly System.ValueTuple`2_**

This indicates that your unity project is not using .NET 4.x. This project was developed using .NET core 2.1. If you go into your player settings (Edit > Project Settings > Player) in Unity, you can change the scripting runtime version from .NET 3.5 equivalent to .NET 4.x equivalent. For a more detailed explanation, please check this page: https://docs.microsoft.com/en-us/visualstudio/cross-platform/unity-scripting-upgrade?view=vs-2019