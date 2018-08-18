Technologies: Scala, Akka(http, actor, persistence, cluster), Kafka

Main algorithm:
1. get all cities
2. for each city:
  a) get all places
  b) create persistence actors
  c) calculate events for every place if any occured
  d) persist events
  e) send ONLY events to message queue(Kafka)
  f) kill all persistence actors
3. repeat in 12 hours 
