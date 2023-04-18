Explain the levels of abstraction in AWS to someone without a technical background.

The first layer is the physical infrastructure layer, which includes the actual servers, storage devices, and networking equipment that make up the AWS data centers. This layer is typically managed by AWS staff and is not accessible to most users.

The next layer is the virtualization layer, which allows users to create virtual machines (VMs) that can run various operating systems and applications. This layer is often referred to as Infrastructure as a Service (IaaS), as it provides users with the raw computing resources they need to build and run their applications.

Above the virtualization layer is the platform layer, which provides higher-level services like databases, messaging, and application hosting. This layer is often referred to as Platform as a Service (PaaS), as it provides users with a complete platform for building and running their applications without having to manage the underlying infrastructure.

Finally, at the highest level of abstraction is the application layer, which includes services like machine learning, artificial intelligence, and data analytics. This layer is often referred to as Software as a Service (SaaS), as it provides users with fully functional software applications that they can use directly without having to worry about the underlying infrastructure or platform.

What are the control plane and data plane responsible for in container abstraction?
The control plane is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. THe data plane is responsible for providing capacity so that those containers can actually run and connect to a network. 

Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
Lambda is an execution environment that allows an AWS customer to run a single function. Lambda is special because it is an event driven model. 