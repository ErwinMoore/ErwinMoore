# TryHackMe: Client-Server Basics

**Status:** Completed
**Date completed:** November 28, 2026
**Path:** Pre-Security / Computer Fundamentals
**Listed time:** 60 minutes
**Room:** [Client-Server Basics](https://tryhackme.com/room/clientserverbasics)

## Goal
A beginner room on the client-server model: how one computer asks another for a service, and the basic ideas behind clients, servers, networks, ports, protocols, and DNS.

## What the room covers
The room starts with why computers were connected in the first place (early networks that led to the internet) and then uses a pizza-order analogy to explain how a client and a server work together.

- **Client and server:** the client always starts the request. In a typical example, a web browser is the client that asks for a page, and the server is the system that sends it back.
- **Request and response:** if a request is not formatted correctly, or the resource is not available, the server can send an error response instead of the thing that was asked for.
- **Protocol:** the agreed "language" for that exchange, including which commands are understood, how a request is structured, and what responses (including errors) should look like.
- **Port:** how a client reaches a specific service on a server. One server can run several services at once, each identified by a different port.
- **DNS and IP addresses:** a website name has to be turned into an Internet Protocol (IP) address, the same way a place name is turned into a location, before the request can reach the server.
- **HTTP(S) in practice:** HTTP is a stateless client-server protocol used on the web. The room focuses on the GET method, which retrieves a resource, and has you inspect a real GET request and response in a browser's developer tools (scheme, host, filename, address, and status, plus the response header and body). Prompts, flags, and answers are not posted here.

## What I learned
- Networked computers specialize: one side asks for a service, the other provides it, and the client is the side that starts that conversation.
- Ports, protocols, DNS, and IP addresses are the basic pieces that make that conversation possible.
- Opening a website is not a single opaque step. Behind the scenes, the browser builds an HTTP GET request, and the server replies with a status and the content.

## Why it matters for security
Almost every service you use, from a website to a login page, follows this model. Understanding who initiates the request, which port and protocol are in use, and what a normal response looks like is a foundation for later work such as enumerating services, reading web traffic, and spotting failed or unexpected requests.

## How it maps to Security+
- The client-server model and how network services are reached
- Ports and protocols as a way to identify and use a service
- DNS name resolution and IP addressing
- HTTP methods, status codes, and the difference between a request and a response
