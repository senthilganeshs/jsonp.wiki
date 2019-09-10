# Overview
This document discusses the design of purejson parser and opens the discussion for any scope for optimisation which doesn’t violate the object oriented programming principles.

# Design

Json supports limited data types and nested structures. Hence object composition becomes natural design choice in handling the complexity of the parsing.

## Parser
Given a string, it returns a value associated with the input. It relies heavily on object composition for code reuse. Due to this, the current implementation doesn’t handle the array and json types quite well. If value inside array or json type is found to be a complex type(array or json), then it skips those characters and attempts to parse them separately again. This causes the same text to be looked at twice and it will worsen if there more nested structures.

## Generator
Generator implementation is simple and straight forward since it renders corresponding tags surrounding the value if the value is of any particular type.

# Value
Value implementation is straightforward. If the api called and the implementation matches, it invokes the passed consumer action. It simply returns the value object otherwise.
This helps us keep the api fluent and more readable for consumers. This also avoids us from supporting POJO To JSON and JSON to POJO for our parser. The APIS are more readable that it removes the need for having the POJO for readability.

 
