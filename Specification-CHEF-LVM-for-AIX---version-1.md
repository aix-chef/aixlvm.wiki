The first version of CHEF LVM for AIX contains basic feature to manage storage tools for AIX

# Volume Group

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

# Logical Volume

As an AIX chef administrator, I want to be guaranteed that a JFS2 logical volume exists on a volume group.

Chef receive should be:
#### Actions
<table>
  <tr>
    <th>Action</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>:create</td>
    <td>(default) Creates or modifies an AIX JFS2 logical volume</td>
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
    <td>(name attribute) Name of the logical volume</td>
    <td><tt>datalv</tt></td>
    <td></td>
  </tr>
  <tr>
    <td>volume_group</td>
    <td>(required) Volume group in which to create the new logical volume (not required if the volume is declared inside of an `lvm_volume_group` block)</td>
    <td><tt>datavg</tt></td>
    <td></td>
  </tr>
  <tr>
    <td>size</td>
    <td>(required) Minimum size of the logical volume in MB. The actual size allocated my be slightly greater.
    </td>
    <td>
    </td>
    <td></td>
  </tr>
  <tr>
    <td>copies</td>
    <td>(optional) Number of copies of each logical partition. Legal values are <tt>1, 2, 3</tt></td>
    <td>2</td>
    <td>1</td>
  </tr>
</table>

#### Examples
```
aixlvm_logical_volume 'home' do
        group 'datavg'
        size   512 //  MB
        copies 2
        action :create
end
```

### Behaviour
* If the logical volume does not exist a __JFS2__ logical volume will be created as specified
* If the logical volume exists it will be modified to reflect the specified parameters.

### Error cases

* Volume group doesn't exist.
* Logical volume is a member of a different volume group
* Insufficient space available in the volume group to allocate the requested size
* When reducing the size of an LV, the new size is less than the used space
* Illegal number of copies
