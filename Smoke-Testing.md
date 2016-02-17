# How to do a minimal 'smoke test' of Openwsman

## About Openwsman

Openwsman is an open-source implementation of the [WS-Management](https://en.wikipedia.org/wiki/WS-Management) stack.

## About the WS-Management stack

WS-Management is a _resource management protocol_, allowing operations like

* create
* delete
* search (enumerate)
* read (get)
* write (put)

on _resources_.

A resource is anything that has

* a type (class)
* a unique id (end point reference)
* properties (key and value)

## Primary use case

The primary use case for WS-Management is to transport [Common Information Model](https://en.wikipedia.org/wiki/Common_Information_Model_(computing)) (CIM) data.

CIM is used to represent and manage elements in an IT environment. Think of physical elements like [Computers](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387219(v=vs.85).aspx), [Storage Media](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387967(v=vs.85).aspx), Routers, or logical elements like [Operating Systems](), [Processes](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387976(v=vs.85).aspx), etc.