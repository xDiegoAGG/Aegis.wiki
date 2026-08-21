<html><head></head><body><h1>AEGIS</h1>
<p><strong>Autonomous recovery platform for microservices applications</strong></p>
<p><em>Capstone project proposal — Course: IT Infrastructure</em></p>
<p>Conceptual definition, scope, and initial design document</p>
<hr>
<h2>Table of contents</h2>
<ol>
<li>Executive summary</li>
<li>Context: IT Infrastructure Capstone project</li>
<li>Problem addressed by Aegis</li>
<li>Research question</li>
<li>General objective</li>
<li>Specific objectives</li>
<li>Specific prototype use case</li>
<li>What happens before Aegis intervenes</li>
<li>General architecture</li>
<li>Full operational flow</li>
<li>Context Aegis queries</li>
<li>Declarative policies</li>
<li>The two layers of the decision</li>
<li>Mathematical model I: dynamic priority calculation</li>
<li>Mathematical model II: configuration space</li>
<li>Mathematical model III: constraints</li>
<li>Mathematical model IV: performance estimation</li>
<li>Mathematical model V: multi-objective optimization</li>
<li>Where does linear programming fit in?</li>
<li>Planned algorithms and methods</li>
<li>Full example</li>
<li>Difference from Kubernetes HPA</li>
<li>Metrics to evaluate the project</li>
<li>Proposed technology scope</li>
<li>Out of scope</li>
<li>Design principles</li>
<li>Expected outcome</li>
<li>Next steps</li>
<li>Summary to present to the professor</li>
</ol>
<hr>
<h2>1. Executive summary</h2>
<p>Aegis is a Capstone project proposal for the IT Infrastructure course. The project consists of designing and implementing an autonomous recovery platform for microservices-based applications deployed in containers on Kubernetes, running on AWS infrastructure using Amazon EKS.</p>
<p>The core problem is not detecting incidents or replacing Kubernetes. Aegis focuses on deciding which recovery action to apply when a system is already degraded and the external observability layer has generated an event. To do this, Aegis receives the notification, queries the operational context, interprets declarative business policies, dynamically calculates the priority of the objectives, generates recovery alternatives, discards the infeasible ones, estimates the expected behavior of each alternative, and selects the best feasible solution through a multi-objective optimization model.</p>
<p>The initial scope focuses on a specific, controlled case: degradation of a microservice caused by overload due to a traffic increase. The actions considered will be horizontal, vertical, and hybrid scaling. The project aims to demonstrate that, under certain conditions, an adaptive decision strategy can select a more suitable alternative than always applying a single fixed scaling strategy.</p>
<h2>2. Context: IT Infrastructure Capstone project</h2>
<p>The proposal is framed as an integrative IT Infrastructure project. For this reason, Aegis combines cloud infrastructure, distributed systems, scalable applications, containers, orchestration, observability, automation, and decision models.</p>
<p>The microservices application constitutes the experimental system. Kubernetes and AWS EKS constitute the execution infrastructure. Prometheus and Alertmanager form an external observability layer. Aegis represents the central research and development component: a decision and recovery layer sitting between observability and the execution infrastructure.</p>
<h2>3. Problem addressed by Aegis</h2>
<p>When a service degrades, multiple recovery actions are possible. However, there isn't necessarily a single action that is best under all circumstances. Increasing the number of replicas can reduce the load per Pod and improve availability, while increasing resources per replica can improve processing capacity without multiplying the number of Pods. A hybrid combination can offer another balance.</p>
<p>The difficulty arises when the decision must simultaneously consider several objectives: latency, availability, recovery time, resource utilization, and cost or additional infrastructure consumption. A fixed strategy may work well in one scenario and be suboptimal in another.</p>
<p>Therefore, Aegis's problem is to automatically select a recovery strategy suited to the system's current state, respecting the constraints set by the organization and mathematically justifying why one alternative was preferred over the others.</p>
<h2>4. Research question</h2>
<p>Is it possible to automatically select a recovery strategy for a microservice deployed on Kubernetes through a multi-objective decision mechanism that dynamically calculates the priority of objectives based on the system's current state and declarative policies, while respecting previously defined operational constraints?</p>
<h2>5. General objective</h2>
<p>Design and implement Aegis, an autonomous recovery platform for microservices applications deployed on Kubernetes over AWS EKS, capable of automatically selecting and executing a recovery strategy in response to overload-caused degradation, using declarative policies, dynamic priority calculation, and multi-objective optimization.</p>
<h2>6. Specific objectives</h2>
<ul>
<li>Define an architecture that integrates an external observability layer, a decision engine, and execution mechanisms on Kubernetes.</li>
<li>Design a declarative policy schema in YAML to express objectives, limits, constraints, and permitted actions.</li>
<li>Implement a dynamic priority-calculation mechanism that does not depend on fixed weights manually defined by an administrator.</li>
<li>Define a discrete space of horizontal, vertical, and hybrid recovery alternatives.</li>
<li>Automatically filter out configurations that violate policy constraints or available capacity.</li>
<li>Develop a deterministic model to estimate the expected behavior of each alternative.</li>
<li>Implement a multi-objective utility function to select the most suitable feasible alternative.</li>
<li>Execute the selected decision via Kubernetes and subsequently verify the result.</li>
<li>Evaluate Aegis's behavior against fixed recovery strategies and, where feasible, against conventional scaling mechanisms.</li>
</ul>
<h2>7. Specific prototype use case</h2>
<blockquote>
<p><strong>Note:</strong> the specific microservice on which Aegis will be tested has not yet been decided. The only thing defined so far is that the experimental application will be <strong>MyBookstore</strong>, and that Aegis will be applied to one of its microservices (to be determined during the design phase).</p>
</blockquote>
<p>The prototype will center on <strong>MyBookstore</strong>, a web e-commerce application oriented toward book sales. It lets users browse a catalog, view the details of each title, manage a wish list, add products to a cart, and place orders, all within an online store experience.</p>
<p>Users can register and log in, browse the catalog, apply search filters by title, author, or price range, read and post reviews on books, maintain a personal list of favorites, and complete the purchase flow through order confirmation.</p>
<h3>MyBookstore architecture</h3>
<p>MyBookstore is built on a distributed architecture approach, combining microservices and serverless components:</p>
<ul>
<li><strong>Frontend:</strong> a single-page application built in React, hosted as a static site on Amazon S3.</li>
<li><strong>Microservices backend:</strong> a set of Node.js services deployed on an Amazon EKS (Kubernetes) cluster, responsible for authentication, user management, the catalog, reviews, the cart, and orders.</li>
<li><strong>Serverless components:</strong> specific features such as advanced search and the wish list are implemented as AWS Lambda functions.</li>
<li><strong>Persistence:</strong> user and authentication information is stored in PostgreSQL databases on Amazon RDS, while the catalog, reviews, carts, orders, and wish lists live in Amazon DynamoDB.</li>
<li><strong>Unified entry point:</strong> an Amazon API Gateway centralizes all HTTP traffic and routes it to the corresponding microservice or Lambda function.</li>
</ul>
<p>All of MyBookstore's infrastructure is managed via Infrastructure as Code (IaC) using Pulumi with TypeScript, allowing the full environment to be reproduced automatically.</p>
<p>The experimental scenario will be an overload situation produced by a controlled traffic increase on the target microservice (still to be defined). The additional load will cause observable degradation, for example through increased CPU utilization, increased latency, and eventually an increased error rate.</p>
<p>This is Aegis's initial use case: recovering from the degradation of a MyBookstore microservice caused by overload.</p>
<h2>8. What happens before Aegis intervenes</h2>
<p>Incident detection is out of scope for Aegis. Prometheus collects metrics, and its alerting rules determine when a condition warrants notification. Alertmanager then forwards the event to Aegis.</p>
<p>For example, an external rule might determine that a service should generate an alert if its P95 latency exceeds a threshold for a given period. That rule belongs to Prometheus's configuration, not to Aegis's algorithm.</p>
<p>Therefore, the alert answers the question: "When should Aegis wake up?" Aegis answers a different question: "Now that there is an incident, what is happening, what alternatives do I have, and what is the best permitted action?"</p>
<h2>9. General architecture</h2>
<pre><code>┌─────────────────────────────────────────────┐
│         EXTERNAL OBSERVABILITY LAYER         │
│                                               │
│       Prometheus → Rules → Alertmanager      │
└───────────────────────┬───────────────────────┘
                         │ Event / Webhook
                         ▼
┌─────────────────────────────────────────────┐
│                    AEGIS                     │
│                                               │
│   1. Receives event                          │
│   2. Queries context                         │
│   3. Reads YAML policy                       │
│   4. Calculates dynamic priorities           │
│   5. Generates candidates                    │
│   6. Filters by constraints                  │
│   7. Estimates outcomes                      │
│   8. Optimizes and selects                   │
│   9. Executes recovery                       │
│  10. Verifies result                         │
└───────────────────────┬───────────────────────┘
                         │ Kubernetes API
                         ▼
              Kubernetes / AWS EKS
</code></pre>
<h2>10. Full operational flow</h2>
<ol>
<li>The application operates under normal conditions.</li>
<li>Traffic to the system is increased in a controlled manner.</li>
<li>The target microservice begins to degrade.</li>
<li>Prometheus observes the metrics and an external rule generates an alert.</li>
<li>Alertmanager sends the event to Aegis.</li>
<li>Aegis receives the event as a trigger, not as sufficient information to decide.</li>
<li>Aegis queries the current operational state.</li>
<li>Aegis loads the business policy corresponding to the service.</li>
<li>Aegis dynamically calculates the priorities of the objectives.</li>
<li>Aegis generates candidate configurations.</li>
<li>Aegis discards infeasible alternatives.</li>
<li>Aegis estimates the expected behavior of the remaining alternatives.</li>
<li>Aegis builds and evaluates the multi-objective function.</li>
<li>Aegis selects the best feasible configuration $D^*$.</li>
<li>Aegis executes the change via Kubernetes.</li>
<li>Aegis waits for stabilization and re-checks the metrics.</li>
<li>If the required conditions were restored, recovery ends; if not, Aegis may proceed with the next permitted alternative.</li>
</ol>
<h2>11. Context Aegis queries</h2>
<ul>
<li>Affected service and event type.</li>
<li>Current replicas.</li>
<li>CPU and memory allocated per Pod.</li>
<li>Actual CPU and memory usage.</li>
<li>Latency.</li>
<li>Request rate.</li>
<li>Error rate.</li>
<li>Pod status and availability.</li>
<li>Available cluster capacity.</li>
<li>Maximum permitted configurations.</li>
<li>Objectives and constraints defined in the policy.</li>
</ul>
<h2>12. Declarative policies</h2>
<p>Policies represent requirements previously defined by the organization. Aegis does not invent business limits. For example, the company might declare that the maximum acceptable latency is 500 ms or that the maximum recovery time is 120 seconds.</p>
<p>A conceptual example would be (the service name is illustrative, since MyBookstore's actual microservice has not yet been defined):</p>
<pre><code class="language-yaml">policy:
  service: mybookstore-&lt;microservice-to-be-defined&gt;

  objectives:
    latency:
      target: 300ms
      maximum: 500ms
    availability:
      target: 99.9%
    recovery_time:
      target: 60s
      maximum: 120s

  resources:
    replicas:
      min: 2
      max: 8

  actions:
    horizontal: true
    vertical: true
    hybrid: true
</code></pre>
<p>The policy defines what must be respected, what service level is desired, and which actions are authorized. However, it does not necessarily define the weights of the objective function. Aegis calculates those weights dynamically.</p>
<h2>13. The two layers of the decision</h2>
<p>Aegis's decision can be understood as two chained processes:</p>
<ol>
<li><strong>Dynamic priority calculation:</strong> determines which objectives matter most given the current state.</li>
<li><strong>Alternative optimization:</strong> using those priorities, selects the recovery configuration with the highest utility.</li>
</ol>
<p>Therefore, Aegis does not directly receive a fully fixed objective function. The function's structure exists, but its weighting adapts to the context.</p>
<h2>14. Mathematical model I: dynamic priority calculation</h2>
<p>For each objective $i$, Aegis calculates a deviation or urgency measure. Conceptually:</p>
<p>$$s_i = f(x_i, t_i, l_i)$$</p>
<p>where $x_i$ represents the current value of a metric, $t_i$ the desired target, and $l_i$ the limit or reference defined by the policy.</p>
<p>The measures are then normalized to obtain priorities:</p>
<p>$$w_i = \dfrac{s_i}{\sum_j s_j}$$</p>
<p>In this way, the priorities satisfy:</p>
<p>$$\sum_i w_i = 1$$</p>
<p>The intent is that the weights should not come from an arbitrary choice made by the administrator. If latency is far above target while other indicators are relatively close to their desired values, its priority may increase. If the context changes, the priority distribution changes as well.</p>
<h2>15. Mathematical model II: configuration space</h2>
<p>A recovery configuration can be represented as:</p>
<p>$$D = (r, c, m)$$</p>
<p>where $r$ is the target number of replicas, $c$ the CPU allocated per replica, and $m$ the memory allocated per replica.</p>
<p>Aegis will not consider every possible combination. A discrete, controlled space of candidates will be used. For example:</p>

Candidate | Type | Replicas | CPU | Memory
-- | -- | -- | -- | --
H1 | Horizontal | 3 | 500m | 512Mi
H2 | Horizontal | 4 | 500m | 512Mi
V1 | Vertical | 2 | 1000m | 512Mi
V2 | Vertical | 2 | 500m | 1024Mi
HY1 | Hybrid | 3 | 750m | 768Mi


<h2>25. Out of scope</h2>
<ul>
<li>Building Prometheus.</li>
<li>Building Alertmanager.</li>
<li>Designing an anomaly-detection system.</li>
<li>Creating alerting rules as a core Aegis contribution.</li>
<li>Using LLMs, generative AI, or conversational agents.</li>
<li>Training machine-learning models on historical data.</li>
<li>Initially solving every type of infrastructure failure.</li>
<li>Allowing Aegis to freely modify business policies.</li>
</ul>
<h2>26. Design principles</h2>
<ul>
<li>Separation between observability, decision, and execution.</li>
<li>Separation between business policies and the decision algorithm.</li>
<li>Dynamic weights instead of fixed manual weighting.</li>
<li>Reproducible, explainable decisions.</li>
<li>Discrete, controlled action space.</li>
<li>Explicit constraints before optimizing.</li>
<li>Verification after every action.</li>
<li>Use of standard infrastructure components instead of reinventing the observability layer.</li>
</ul>
<h2>27. Expected outcome</h2>
<p>The expected outcome is a functional prototype deployed on AWS EKS capable of completing the cycle:</p>
<pre><code>External event → Context → Policy → Dynamic priorities →
Candidates → Constraints → Estimation → Optimization → Execution →
Verification
</code></pre>
<p>Aegis's main contribution would not simply be scaling Pods. It would be demonstrating a structured way of selecting a recovery strategy that simultaneously considers objectives and constraints, without relying on manually fixed, arbitrary weights.</p>
<h2>28. Next steps</h2>
<ol>
<li>Formalize the exact formula for calculating deviations and priorities.</li>
<li>Mathematically define the deterministic estimation model.</li>
<li><strong>Select, within MyBookstore, the final microservice on which Aegis will be tested</strong> (still to be defined).</li>
<li>Precisely define the metrics Aegis will query.</li>
<li>Establish the final discrete set of candidates.</li>
<li>Define the final YAML schema.</li>
<li>Determine whether the prototype will use exhaustive evaluation or whether the formulation justifies MILP.</li>
<li>Design the overload experiment and the traffic-generation mechanism.</li>
<li>Define the comparison scenarios against fixed strategies.</li>
</ol>
<h2>29. Summary to present to the professor</h2>
<p>Aegis is an IT Infrastructure Capstone proposal to design an autonomous recovery platform for microservices applications deployed on Kubernetes and AWS EKS. The experimental application is <strong>MyBookstore</strong>, an online bookstore built with a microservices architecture (React + S3, Node.js on EKS, Lambda functions, RDS and DynamoDB, with Amazon API Gateway as the entry point). The specific MyBookstore microservice on which the experiment will run has not yet been decided. The initial use case is the degradation of that microservice due to overload. Prometheus and Alertmanager remain outside Aegis's scope and only provide the incident trigger.</p>
<p>When Aegis receives the event, it queries the operational context and a declarative organizational policy. The policy establishes objectives, limits, and permitted actions, but does not manually set the decision weights. Aegis dynamically calculates the priority of each objective based on the current state, generates horizontal, vertical, and hybrid alternatives, discards infeasible ones, estimates their behavior, and selects the feasible alternative with the highest utility via multi-objective optimization. It then executes the change through Kubernetes and verifies whether the recovery was effective.</p>
<p>The project combines cloud infrastructure, Kubernetes, microservices, distributed systems, observability, automation, and mathematical optimization. Its contribution is focused on the recovery decision layer, not on reinventing observability or building a generative-AI-based system.</p></body></html>