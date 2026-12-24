# Lunch Agentic Load Testing

Catch Problems during Staging, dont wait for Prod.

1. Point N Cloud Computer-use Agents of X,Y,Z... profile classes to your frontend
2. They will use your app like a real user during a period P of time, load testing not only your stateless services, but also your statefull services. Some profiles will also emulate bad user behavior such as doing the same thing multiple times, trolling, etc
3. Also set a scaling configuration for how many more agents start using your app, this will test if your app can scale well under multiple different scaling scenarios
4. Get a report detailing resource usage, performance metrics and cost profiling for all the scenarios, comparing with the single user baseline
