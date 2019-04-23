React Ecosystem:
* Shallow Rendering:
  * useful to testing a component as a unit.
  * has many methods to test inputs & outputs
  * ex. ` it('renders an .icon-star', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find('.icon-star')).to.have.lengthOf(1);
  });`

* Static Rendering:
  * Use render to generate html, analyze that html structure.
  * ex. `  it('rendered the title', () => {
    const wrapper = render(<Foo title="unique" />);
    expect(wrapper.text()).to.contain('unique');
  });
`

* Full Rendering API:
  * useful when ypu have components interacting.
  * must run in an env that 'looks like' a browser
  * could use jsdom (headless browser implemented in JS)
  * ex. `describe('<Foo />', () => {
  it('calls componentDidMount', () => {
    sinon.spy(Foo.prototype, 'componentDidMount');
    const wrapper = mount(<Foo />);
    expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
  });`

* Snapshot Testing:
  * testing that UI does not change unexpectedly
  * renders ui, takes snapshot, compares to existing snapshot
  * ex. `it('renders correctly', () => {
  const tree = renderer
    .create(<Link page="http://www.facebook.com">Facebook</Link>)
    .toJSON();
  expect(tree).toMatchSnapshot();
});`
  * to update snapshots, run `jest --updateSnapshot`
