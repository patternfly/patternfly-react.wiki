# Release Notes 

## PatternFly React 2.0 (DRAFT)
**Please note**: the PatternFly React 2.0 release contains breaking changes to the `Wizard` and moves PatternFly React onto React 16.3. Going forward, all consumers of PatternFly React will receive a warning if they are not using React `^16.3.1` or  compatible versions. 

Existing components will continue to function in previous versions of React, however all components which begin to make use of React 16.3 APIs will require React 16.3+ downstream. This includes API changes for the new [Context API](https://reactjs.org/blog/2018/03/29/react-v-16-3.html#official-context-api), [createRef API](https://reactjs.org/blog/2018/03/29/react-v-16-3.html#createref-api),  component [Lifecycle API](https://reactjs.org/blog/2018/03/29/react-v-16-3.html#component-lifecycle-changes), and [Strict Mode](https://reactjs.org/blog/2018/03/29/react-v-16-3.html#strictmode-component) (yet to be adopted).

The following React lifecycle patterns are changing going forward and should be considered in all future PRs:

* `componentWillMount` : we should now use `componentDidMount` instead
* `componentWillUpdate`: we should now use `componentDidUpdate` instead
* `componentWillReceiveProps`: we should now use `getDerivedStateFromProps` instead

The `StatefulWizardPattern` is the first PatternFly React component to consume `getDerivedStateFromProps`. There are also breaking changes introduced for those that were consuming `Wizard` before. We've elected to make all instances of the `Wizard` component use `Modal` internally after the design decision to no longer support embedded wizard patterns in PatternFly. More about this can be read on the design issue [here](https://github.com/patternfly/patternfly-design/issues/532).

### Wizard Changes
If you're already consuming the existing `Wizard`, you'd need to minimally apply the following changes downstream:

* The Wizard component is now a Modal component and should no longer be a child to the Modal component.
* Set the `show`, and `onHide` properties for the modal on the Wizard component itself.
* Use Wizard.Header, Wizard.Body, and Wizard.Footer components rather than the Modal counterparts.
* Pass the callback function for the close button in the header to the Modal.Header as `onClose`
 
Before:
```
<Modal show={showModal} onHide={this.close} dialogClassName="modal-lg wizard-pf">
   <Wizard>
    <Modal.Header>
      <button className="close" onClick={this.close} aria-hidden="true" aria-label="Close">
        <Icon type="pf" name="close" />
      </button>
     <Modal.Title>Wizard Title</Modal.Title>
   </Modal.Header>
   <Modal.Body className="wizard-pf-body clearfix">
     <Wizard.Row>
       <Wizard.Main>

         ...your wizard contents here

       </Wizard.Main>
     </Wizard.Row>
   </Modal.Body>
   <Modal.Footer className="wizard-pf-footer">
    <Button bsStyle="default" className="btn-cancel" onClick={this.close}>
     Cancel
    </Button>
    <Button bsStyle="default" disabled>
      <Icon type="fa" name="angle-left" />Back
    </Button>
    <Button bsStyle="primary" disabled>
      Next
      <Icon type="fa" name="angle-right" />
    </Button>
   </Modal.Footer>
 </Wizard>
</Modal>
```

After:
```
<Wizard show={showModal} onHide={this.close}>
  <Wizard.Header onClose={this.close} title="Wizard Title" />
  <Wizard.Body>
    <Wizard.Row>
      <Wizard.Main>

         ...your wizard contents here

      </Wizard.Main>
    </Wizard.Row>
  </Wizard.Body>
  <Wizard.Footer>
   <Button bsStyle="default" className="btn-cancel" onClick={this.close}> Cancel</Button>
   <Button bsStyle="default" disabled>
    <Icon type="fa" name="angle-left" />
    Back
   </Button>
   <Button bsStyle="primary" disabled>
    Next
    <Icon type="fa" name="angle-right" />
   </Button>
  </Wizard.Footer>
</Wizard>
```

Please reach out on [patternfly-react slack](https://patternfly.slack.com/messages/C4FM977N0/) if you have any issues.