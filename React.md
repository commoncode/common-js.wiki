 * [React Documentation](http://facebook.github.io/react/)
 * [Relay & GraphQL for communicating to the server](https://facebook.github.io/relay/)
 * [Testing React apps with Webpack, Karma & Jasmine (rather than Jest) ](http://kentor.me/posts/testing-react-and-flux-applications-with-karma-and-webpack/)

Falcor
------
Summary from http://netflix.github.io/falcor/starter/why-falcor.html:
 * Created to tackle the problems of REST & RPC, neither of which were suitable for Netflix application architecture
 * Uses the "One model _everywhere_" principle
 * Models are essentially proxies to enable asynchronous lookups, similar to Backbone but allowing you to choose what parts to fetch from the server
 * Falcor on the server:
   * Single api endpoint
   * Routing
   * Model definitions/backing
 * Falcor on the client:
   * Model proxies
   * Batching with idempotent operations
   * Caching
   * Path optimisation
 * JSON graph:
   * a JSON tree with symbolic links "like the unix filesystem" in order to remove duplicates
   * uses array-like maps/objects in order to allow slicing and preservation keys
   * allows for fine-grained resources
 * Dynamic models assembled with "Virtual Models"

Relay
-----
 * Good introductory overview: https://youtu.be/IrgHurBjQbg?t=12m24s
 * Relay data requirements are declared using "containers": "higher order react components" that let other components "encode their data requirements"
 * Or, in more generic software terms: containers are React component wrappers/decorators which add the data requirements in the form of a GraphQL query. The result can be used like a regular React component. Internally, the component being wrapped receives the data as props.
 * Uses GraphQL to query the server
 * Points of interest in understanding how to setup a GraphQL server: https://keywordbrain.com/blog/understanding-graphql-server/
 * Play with relay!  http://facebook.github.io/relay/prototyping/playground.html
 * Similar to falcor, uses a single api endpoint and model schema definitions using json
 * http://red-badger.com/blog/2015/08/28/give-it-5-days-facebook-relay-and-graphql/
 * GraphQL server summary: https://keywordbrain.com/blog/understanding-graphql-server/
 * http://hueypetersen.com/posts/2015/09/30/quick-look-at-the-relay-store/