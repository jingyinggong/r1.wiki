{code:java}
-(BOOL) testChinese: (NSString*) str {
    unichar chinese;
    BOOL bl = NO;
    for(int i = 0; i < [str length]; i++) {
        chinese = [str characterAtIndex:i];
        if(chinese >= 0x4e00 && chinese <= 0x9fff) {
            bl = YES;
        }
    }
    return bl;

}

-(NSString*) maskData:(NSString*) str {
    NSString *result = @"";
    NSArray *stars = [NSArray arrayWithObjects:@"*", @"**", @"***", @"****", @"*****", @"******", @"*******", nil];
    if([self testChinese: str]) {
        NSUInteger l = [str length];
        NSString *lastChar = [str substringFromIndex: l - 1];
        if(l > 1) {
            result = [result stringByAppendingString:[stars objectAtIndex:l - 2]];
        }
        result = [result stringByAppendingString:lastChar];
    } else {
        NSArray* arr = [str componentsSeparatedByString:@" "];
        NSUInteger l = [arr count];
        if(l > 1) {
            result = [result stringByAppendingString:[stars objectAtIndex:l - 2]];
        }
        result = [result stringByAppendingString:[arr objectAtIndex:arr.count - 1]];
    }
    NSLog(@"%@ masked = %@", str, result);
    return result;
}


@end
{/code}