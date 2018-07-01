# Nuxeo C++ Client

## Why?
Having a C++ client expands our advantages in multiple fields. As you may know, C++ is extensively used in IoT, Financial and Augmented and Virtual Reality applications. Such client can give us opportunities to communicate with Nuxeo platform on close to hardware levels. It may sound as a ridiculous idea. Although, being able to serve digital content or even configuration over network right to the embedded applications makes sense when we think about use cases for Microsoft Hololens and Google Glasses. 

For instance Google Glasses used in Boeing to provide assistance for engineers without destruction on 3rd tools (laptops, phones, etc).

![Google Glass example](https://intranet.nuxeo.com/nuxeo/nxfile/default/b91cb41e-2846-462e-8757-e53a09c0065c/picture:views/3/content/empty_picture.png)

 In modern era, we see new devices almost everyday. Due to such frequency, we cannot afford to dedicate our teams to each new entry. A C++ client is a way to go, due to the fact that the vast majority of software for such devices developed first of all in C++ and then and only then migrated/wrapped into other languages (Python, C#, Java). 

Here is my starting point. If someone will accidentally find this note, you are very welcome to collaborate.
[GitHub Project](https://github.com/andreinechaev/NuxeoCPP)

## Challenges

Developing a public API in C++ has some very known challenges. The language does not have a commonly used dependency manager. Therefore a wide variety of network libraries and frameworks makes it difficult if not impossible to go with the right one. One can use the client within Unreal Engine, another might work with QT, when an embedded developer would rather go with libcurl. 
Such a wild zoo requires an abstraction over Network API within the client. Shortly speaking, the client should be network-library-agnostic. With this in mind we can build a truly generic library that will be used across all possible solutions. 

#### Note

At the current moment as a dependency manager [Conan](https://conan.io/) was chosen. Due to it's massive popularity and community sport. The dependency manager was brought to the project with only one dependency in mind - [Poco](https://pocoproject.org/) - that satisfies all Network API requirements the client has. 
There is also a task planned - make our C++ client available at [Conan](https://conan.io/) to support Open-Source and nice tool.

The project uses [Conan](https://conan.io/) along with CMake. `CMakeList.txt` contains a call to the dependency manager to pull other dependencies. Due to tendency to make the project agnostic from a Net library, consider using explicit dependency on the source code.

## Why Not Vanilla C? 
A kitten dies every time someone writes HTTP Client in C. Could not let it happen. 
