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

#### How to get the files inside a folder in Supporting Files
[ref](http://stackoverflow.com/questions/11260150/how-to-get-the-files-inside-a-folder-in-supporting-files-in-xcode-4-2)

The Xcode does not generate any folders in your app bundle that corresponds to groups. Any resources added are present in Copy Bundle Resources in your target's Build Phases. You then access your resource under [[NSBundle mainBundle] bundlePath] path.

But if you want to count files under any folder then while adding that folder you must check the option :

"Create folder references for any added folders."

This will create folders and sub-folders in the same hierarchy as you add them.Then you can easily count them in the same manner you are doing above...
```objective-c
NSArray *fileList = [[NSFileManager defaultManager] contentsOfDirectoryAtPath:[[NSBundle mainBundle] resourcePath] error: nil];
NSLog(@"the fileList is %d",[fileList count]);
```
or
```objective-c
NSString *fileUrl = [NSString stringWithFormat:@"%@%@", [[NSBundle mainBundle] resourcePath], @"/audio"];
self.audioList = [[NSFileManager defaultManager] contentsOfDirectoryAtPath:fileUrl error: nil];
```