# case descripton
  We need to create new account through Rop framework.
# Step
  ## Step 1:create the rop request of create new user:

***

  package com.stamen.sample.rop.request;

  import com.stamen.rop.RopRequest;
  import org.springframework.format.annotation.NumberFormat;
  import javax.validation.constraints.DecimalMax;
  import javax.validation.constraints.DecimalMin;
  import javax.validation.constraints.Pattern;

  public class CreateUserRequest extends RopRequest {

    @Pattern(regexp = "\\w{4,30}")//① constraint of the field
    private String userName;

    @Pattern(regexp = "\\w{6,30}")//②
    private String password;
     
    @DecimalMin("1000.00")
    @DecimalMax("100000.00")
    @NumberFormat(pattern = "#,###.##")//③
    private long salary;
    
    //getter and setter...
 }