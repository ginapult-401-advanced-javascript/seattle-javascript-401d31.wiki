[static rendering - enzyme](https://airbnb.io/enzyme/docs/api/shallow.html)
* use enzyme's render function to generate HTML from your React tree - analyze resulting HTML structure
* uses a 3rd party HTML parsing and traversal library Cheerio
* cheerio constructor - CheerioWrapper - methods available on [Cheerio API docs](https://github.com/cheeriojs/cheerio#api)
```
import { render } from 'enzyme';
```
***
[shallow mounting - enzyme](https://airbnb.io/enzyme/docs/api/shallow.html)
* useful to constrain self to testing a component as a unit - ensures that your tests aren't indirectly asserting on behavior of child components
* shallow API calls React lifecycle methods such as componentDidMount and componentDidUpdate
```import { shallow } from 'enzyme';```
test:
```
describe('<MyComponent />', () => {
  it('renders three <Foo /> components', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find(Foo)).to.have.lengthOf(3);
  });
```
***
[full mounting - enzyme](https://airbnb.io/enzyme/docs/api/mount.html)
* full DOM rendering idea for use cases where componenets may interact with DOM APIs or need to test components wrapped in higher order components
* requires that a full DOM API be available at the global scope - has to run in an environment that at least looks like a browser environment
* if you don't want to run your tests in a browser, recommended to using mount is to use a library caled ```jsdom``` - a headless browser implemented completely in JS
* unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means tests can affect eachother if they are using the same DOM
* n.b. use ```.unmount()``` as cleanup
```
describe('<Foo />', () => {
  it('calls componentDidMount', () => {
    sinon.spy(Foo.prototype, 'componentDidMount');
    const wrapper = mount(<Foo />);
    expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
  });
```

***
[snapshot testing](https://jestjs.io/docs/en/snapshot-testing)
* very useful for making sure UI doesn't change unexpectedly
* test case for a mobile app renders UI component, takes a snapshot, compares it to a reference stored alongside the test; fail if no match
* snapshot testing with jest - use a test renderer to quickly generate a serializable value for the React tree
``` import renderer from 'react-test-renderer';```
```
it('renders correctly', () => {
  const tree = renderer
    .create(<Link page="http://www.facebook.com">Facebook</Link>)
    .toJSON();
  expect(tree).toMatchSnapshot();
});
```
snapshot file looks like this:
```
exports[`renders correctly 1`] = `
<a
  className="normal"
  href="http://www.facebook.com"
  onMouseEnter={[Function]}
  onMouseLeave={[Function]}
>
  Facebook
</a>
`;
```
* snapshot artifact should be committed alongside code changes and reviewed as part of code review process
* jest uses pretty-format to make snapshots human-readable during code review
* updating snapshots - fix the issue, make sure tests pass - if intentional implementation change, use ```jest --updateSnapshot``` to tell Jest to regenerate snapshots - or use the ```-u``` flag to regnerate snapshots for all failing tests - can also pass ```--testNamePattern``` to re-record snapshots only for those tests with a pattern match
* external snapshots (.snap files), and inline spanshots
* inline: ``.toMatchInlineSnapshot()```
```
it('renders correctly', () => {
  const tree = renderer
    .create(<Link page="https://prettier.io">Prettier</Link>)
    .toJSON();
  expect(tree).toMatchInlineSnapshot();
});
```
* best practices:
  * treat snapshots as code - commit them and review them - goal is to make it easy to review snapshots in pull requests
  * tests should be deterministic - e.g. clock component with ```Date.now()``` - snpashot will be different every time - use ```mock the Date.now()``` method
  * use descriptive snapshot names
* other: 
  * snapshots not written automatically with CI systems
  * should be committed along with modules they are covering and their tests
  * different from visual regression testing which takes screen shots of webpages and compares pixel by pixel
  * does not replace existing unit testing
  * resolve conflicts manually or by running Jest and inspecting the result
  * no TDD principles with snapshot testing
  * works with code coverage too
***
[deploying react apps to aws cloudfront](https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e)
* ``create-react-app```
* create actual React app to be deployed
```
$ npm install -g create-react-app
$ create-react-app my-shiny-app
```
* create git repo for the source code
```
$ git init
$ git add .
$ git commit -m "Initial commit"
$ git remote add origin git@github.com:qswitcher/my-shiny-app.git
$ git push -u origin master
```
* deployment requirements
  * git push triggering - start a build when we push new commits to the repo
  * npm build - node environment - runs the create-react-app build script to generate the js, html, and css files for the app
  * s3 - place that stores and hosts the files - AWS is Simple Store Service (s3)
  * CDN - Content Delivery Network - CloudFront - serve files from here
* cloudFormation - Infrastructure as Code (IaC) systems - provide it through machine-readable config files - YAML files you upload to CloudFormation - allows for:
  * quick dupe of your infrastructure for deployment into testing and staging environments or differen aws regions
  * can templatize your stack
  * can track changes
* CloudFront - Amazon's CDN - can be configred to serve files from S3 bucket by creating another resource config YAML object under Resources
* CodeBuild - node environment with npm installed - build service for all including NodeJS - just need a YAML file referred to by CodeBuild as a build spec file: pre-build, build, post-build
  * configuration: CodeBuild - configs node build container and build spec; CodeBuildRole - gives CodeBuild access rights to S3, CloudWatch(Logging) and CloudFront
* CodePipeline - Amazon's CI solution - links up with GitHub - use Parameters declaration
  * config has 3 resources - CodePipeline declaration, CodePipelineRole - gives the necessary permissions to start CodeBuild and interact with S3, PipelineBucket - S3 bucket that holds the artifacts from each stage of the pipeline - temp space for sotring results
  * CodePipeline has two stages - 1) source stage - takes GH config, performs checkout of src files, stores it in PipelineBucket; 2) Build stage - takes src files in the PLB and passes it to CB build and triggers the build
* specific steps can be found at the bottom of the article

***
[ci in react/aws](https://medium.com/@kyle.galbraith/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c)
* create a code pipeline with a source stage linked to the GH repo
* when new commit is pushed to master, pipeline autochecks the latest code
* trigger a build step in pipeline - installs dependencies, runs tests, packages our site for deployment
* final step - deploys static site to our s3 static website bucket
* see the link above for specific step-by-step instructions
* How does AWS CodeBuild know how to build our repository? buildspec.yml - is a special file that we put at the root of our repo - in it we configure different phases of the build process like pre_install, build, and post_build