Welcome to the HuangJi.github.io wiki!



### iOS Implementation Example code

#### TableView 
```Objective-C
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    static NSString *CellIdentifier = @"CellIdentifier";

    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:CellIdentifier];
    if (cell == nil) {
        cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:CellIdentifier];
    }

    cell.textLabel.text = [self.dataList objectAtIndex:indexPath.row];
    cell.accessoryType = UITableViewCellAccessoryDetailDisclosureButton;
    return cell;
}
```

```Objective-C
- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return [self.dataList count];
}
```

```Objective-C
- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath {

    DetailViewController *detailView = [self.storyboard instantiateViewControllerWithIdentifier:@"Detail"];
//    [detailView setDetailTitle:[self.dataList objectAtIndex:indexPath.row]];
    detailView.title = [self.dataList objectAtIndex:indexPath.row];

    [self.navigationController pushViewController:detailView animated:YES];
//    [self performSegueWithIdentifier:@"GoToDetailSegue"];
}
```

#### Passing Data Between View Controllers
[ref](http://oleb.net/blog/2012/02/passing-data-between-view-controllers/)
```objective-c
- (IBAction)nextScreenButtonTapped:(id)sender {
    DestinationViewController *destinationController = [[DestinationViewController alloc] init];
    destinationController.name = self.myModel.name;
    [self.navigationController pushViewController:destinationController animated:YES];
}
```
```objective-c
// DestinationViewController.m
- (void)viewDidLoad {
    [super viewDidLoad];
    self.nameTextField.text = self.name;
}
```