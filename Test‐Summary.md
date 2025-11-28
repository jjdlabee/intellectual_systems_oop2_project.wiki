<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test Summary</h1>
<h2>Overview</h2>
<p>This page documents the comprehensive test suite for the Intellectual Systems Game, including test organization, execution, and results.</p>
<hr>
<h2>Test Strategy</h2>
<h3>Testing Approach</h3>
<p>The project follows a <strong>unit testing strategy</strong> focused on:</p>
<ul>
<li><strong>Model Classes</strong> – Testing game entities (Player, Question, Category, Turn, etc.)</li>
<li><strong>Parser Classes</strong> – Testing data format parsing (JSON, XML, CSV)</li>
<li><strong>Reporting Classes</strong> – Testing game summary generation</li>
<li><strong>Logging Classes</strong> – Testing event logging and CSV export</li>
<li><strong>Integration Tests</strong> – Testing components working together</li>
</ul>
<h3>Test Framework</h3>
<ul>
<li><strong>Framework:</strong> JUnit 4</li>
<li><strong>Location:</strong> <code>src/test/java/com/intellectual_systems/AppTest.java</code></li>
<li><strong>Execution:</strong> <code>mvn test</code></li>
</ul>
<hr>
<h2>Test Suite Overview</h2>
<h3>Total Test Count: 28 Essential Tests</h3>
<p>The test suite is organized into 7 categories:</p>

Category | Count | Purpose
-- | -- | --
File Parsing Tests | 6 | Data format parsing (CSV, JSON, XML)
Player Tests | 3 | Player entity and scoring
Question Tests | 3 | Question creation and validation
Category Tests | 3 | Category management
Reporting Tests | 5 | Game summary generation
Logging Tests | 5 | Event logging and CSV export
Integration Tests | 3 | Cross-component interactions


<hr>
<p>Last Updated: November 2025</p></body></html><!--EndFragment-->
</body>
</html>