> Этот репозиторий — форк [bezzad/CaptchaGenerator](https://github.com/bezzad/CaptchaGenerator). Пакет и исходный проект принадлежат их авторам. Локальный вклад ещё предстоит сверить с оригиналом.

[![.NET Windows x64](https://github.com/bezzad/CaptchaGenerator/actions/workflows/dotnet-windows.yml/badge.svg)](https://github.com/bezzad/CaptchaGenerator/actions/workflows/dotnet-windows.yml)
[![.NET Ubuntu x64](https://github.com/bezzad/CaptchaGenerator/actions/workflows/dotnet-ubuntu.yml/badge.svg)](https://github.com/bezzad/CaptchaGenerator/actions/workflows/dotnet-ubuntu.yml)
[![NuGet](https://img.shields.io/nuget/dt/Captcha.Net.svg)](https://www.nuget.org/packages/Captcha.Net)
[![NuGet](https://img.shields.io/nuget/vpre/Captcha.Net.svg)](https://www.nuget.org/packages/Captcha.Net)
[![License](https://img.shields.io/github/license/bezzad/CaptchaGenerator.svg)](https://github.com/bezzad/CaptchaGenerator/blob/master/LICENSE)
[![Generic badge](https://img.shields.io/badge/support-.Net_6-blue.svg)](https://github.com/bezzad/CaptchaGenerator)

# Captcha Generator .Net
Кроссплатформенная библиотека .NET для создания изображений CAPTCHA.

## Возможности

- Поддержка Linux и Windows.
- Совместимость с Docker-образами на базе Linux по документации исходного пакета.

## Установка через [NuGet](https://www.nuget.org/packages/Captcha.Net)

    PM> Install-Package Captcha.Net

## Установка через командную строку .NET

    dotnet add package Captcha.Net

## Пример использования
```csharp
using Captcha.Net;

namespace ConsoleAppSample
{
	class Program
	{
		static void Main(string[] args)
		{
			var captchaGenerator = new CaptchaGenerator();
			var key = captchaGenerator.GenerateCaptchaCode();
			var result = captchaGenerator.GenerateCaptchaImage(200, 100, key);
			File.WriteAllBytes($"captcha.jpg", result.CaptchaByteData);

			Console.WriteLine(result.CaptchBase64Data);
		}
	}
}

```

[Условия использования материалов](LICENSE)
