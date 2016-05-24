The first version of CHEF LVM for AIX contains basic feature to manage storage tools for AIX

# Volume Groupe

As a chef administrator, I want to ensure that a volume group exists and is varied on with list the specified disks (physical volumes) and attributes. If the volume group is a new volume group, then it will be created as a __scalable__ volume group.

Chef receive should be:
#### Actions
<table>
  <tr>
    <th>Action</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>:create</td>
    <td>(default) Creates or modify a volume group</td>
  </tr>
</table>

#### Parameters
<table>
  <tr>
    <th>Attribute</th>
    <th>Description</th>
    <th>Example</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>name</td>
    <td>(optional) Name of the volume group</td>
    <td><tt>'datavg'</tt></td>
    <td>system generated</td>
  </tr>
  <tr>
    <td>physical_volumes</td>
    <td>(required) The device or list of devices to use as physical volumes (if they haven't already been initialized as physical volumes, they will be initialized automatically)</td>
    <td><tt>['hdisk0', 'hdisk1']</tt></td>
    <td></td>
  </tr>
  <tr>
    <td>use_as_hot_spare</td>
    <td>(optional)Sets the sparing characteristics of the physical volume such that it can be used as a hot spare. Legal values are "y" or "n". "y" marks the disk as a hot spare within the volume group it belongs to. "n" removes the disk from the hot spare pool for the volume group.</td>
    <td><tt>y</tt></td>
    <td><tt>n</tt></td>
  </tr>
</table>

#### Examples

Create a volume group called `datavg` comprising 3 disks as a hot spare.

```
aixlvm_volume_group 'datavg' do
        physical_volumes ['hdisk1', 'hdisk2', 'hdisk3']
        use_as_hot_spare   'y'
        action :create
end
```

### Behaviour
* If the volume group does not exist a __scalable__ volume group will be created as specified
* If the volume group exists it will be modified to reflect the specified parameters. The type of the volume group, normal, big or scalable, will not be modified.
  * Physical volumes will be added to or removed from the volume group

### Error cases

* One or more of the specified physical volume names do not exist
* One or more of the specified physical volumes are use in a different volume group
