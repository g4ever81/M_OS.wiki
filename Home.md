NSDictionary *jsondict=[[NSDictionaryalloc]initWithObjectsAndKeys:user_id,@"sender_user_id",@"4",@"role_id",self.strstoreid,@"store_id",self.strbranchid,@"branch_id",self.strgiftid,@"gift_id",convertedString,@"gift_share_message",strrcvrid,@"receiver_user_id",strtransid,@"gift_trans_id",nil];
    NSError * err;
    NSData * jsonData = [NSJSONSerialization dataWithJSONObject:jsondict options:0 error:&err];
    NSString * post = [[NSString alloc] initWithData:jsonData encoding:NSUTF8StringEncoding];
    NSDictionary *dict=[[NSDictionary alloc]init];
    dict = [appDelegate.WBVC sharegiftfbfrds:post];

-(NSDictionary )privacypolicies:(NSString )Requestring
{
    NSString *json=[NSString stringWithFormat:@"%@/privacyPolicy.php?PrivacyPolicy_Request=%@",BASE_URL,Requestring];
    NSURL *url = [NSURL URLWithString:[json stringByAddingPercentEscapesUsingEncoding:NSUTF8StringEncoding]];
    NSURLRequest *request = [NSURLRequest requestWithURL:url];
    
    NSData *serverReply = [NSURLConnection  sendSynchronousRequest:request returningResponse:nil error:nil];
    NSString* responseString = [[NSString alloc] initWithData:serverReply encoding: NSUTF8StringEncoding] ;
    
    NSDictionary *dict=[responseString JSONValue];
    return dict;
}


-(void)saveImageToDocument:(UIImage *)ProfileImage
{
    NSString* documentsPath = [NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES) objectAtIndex:0];
    NSString* filePath = [documentsPath stringByAppendingPathComponent:@"MyProfilePic.png"];
    BOOL fileExists = [[NSFileManager defaultManager] fileExistsAtPath:filePath];
    NSError *error;
    if (fileExists)
    {
        BOOL success = [[NSFileManager defaultManager] removeItemAtPath:filePath error:&error];
        if (success)
        {
            NSLog(@"Image deleted");
        }
        else
        {
            NSLog(@"Could not delete Image -:%@ ",[error localizedDescription]);
        }
    }
    else
    {
        NSLog(@"Image not exist-:%@ ",[error localizedDescription]);
    }
    
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
    NSString *documentsDirectory = [paths objectAtIndex:0];
    NSString *savedImagePath = [documentsDirectory stringByAppendingPathComponent:@"MyProfilePic.png"];
    NSData *imageData = UIImagePNGRepresentation(ProfileImage);
    BOOL ImageSave= [imageData writeToFile:savedImagePath atomically:NO];
    if (ImageSave)
    {
        NSLog(@"Image save success");
    }
}

- (UIImage *)getProfileImage
{
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory,NSUserDomainMask, YES);
    NSString *documentsDirectory = [paths objectAtIndex:0];
    NSString *getImagePath = [documentsDirectory stringByAppendingPathComponent:@"MyProfilePic.png"];
    UIImage *img = [UIImage imageWithContentsOfFile:getImagePath];
    return img;
}

- (void)RemoveProfileImage
{
    NSString *documentsPath = [NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES) objectAtIndex:0];
    NSString *filePath = [documentsPath stringByAppendingPathComponent:@"MyProfilePic.png"];
    NSError *error;
    BOOL success = [[NSFileManager defaultManager] removeItemAtPath:filePath error:&error];
    if(success)
    {
        
    }
    else
    {
        NSLog(@"Could not delete file -:%@ ",[error localizedDescription]);
    }
}
