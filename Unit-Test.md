# Unit testing framework

[https://phpunit.readthedocs.io/en/9.5/writing-tests-for-phpunit.html](Writing Tests for PHPUnit)

## Overview

PHPUnit is a unit testing framework for the PHP programming language. It is an instance of the xUnit architecture for unit testing frameworks that originated with SUnit and became popular with JUnit. PHPUnit was created by Sebastian Bergmann and its development is hosted on GitHub.

## Test fixture

A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

## Test case

A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. PHPUnit provides a base class, TestCase, which may be used to create new test cases

## Test suite

A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

## Test runner

A test runner is a component that orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

## Basic Example:

The PHPUnit provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.

Here is a short script to test three-string methods:

Testing array operations with PHPUnit:

![](https://github.com/pranto-mr9/Hotel-Booking-Management-System/blob/main/wiki_images/Unit%20Test%20Ex01.png)

##  Usage

1. The tests for a class Class go into a class ClassTest.

2. ClassTest inherits (most of the time) from PHPUnit\Framework\TestCase.

3. The tests are public methods that are named test*. Alternatively, you can use the @test annotation in a method’s docblock to mark it as a test method.

4. Inside the test methods, assertion methods such as assertSame() (see Assertions) are used to assert that an actual value matches an expected value.

## Testing Output

Testing the output of a function or method: 

![](https://github.com/pranto-mr9/Hotel-Booking-Management-System/blob/main/wiki_images/Testing%20the%20output%2001.png)

![](https://github.com/pranto-mr9/Hotel-Booking-Management-System/blob/main/wiki_images/Testing%20the%20output%2002.png)