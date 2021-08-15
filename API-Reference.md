# Schema Types

<details>
  <summary><strong>Table of Contents</strong></summary>

  * [Query](#query)
  * [Mutation](#mutation)
  * [Objects](#objects)
    * [Comment](#comment)
    * [HashTag](#hashtag)
    * [MutationResponse](#mutationresponse)
    * [Place](#place)
    * [Review](#review)
    * [Suggestion](#suggestion)
    * [Token](#token)
    * [User](#user)
    * [authResponse](#authresponse)
    * [loginResponse](#loginresponse)


</details>

## Query
<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>userCheck</strong></td>
<td valign="top"><a href="#queryresponse">QueryResponse</a></td>
<td>Unique한 값에 대한 중복 검사를 진행하는 resolver 입니다. 체크가 필요한 Item을 요청하면 됩니다.</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">email</td>
<td valign="top"><a href="#string">String</a></td>
<td>사용자 Email</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">nickName</td>
<td valign="top"><a href="#string">String</a></td>
<td>사용자 NickName</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>seeProfile</strong></td>
<td valign="top"><a href="#user">User</a></td>
<td>유저에 대한 정보 조회가 필요할때 요청하는 resolver입니다. 조회 기준은 userName(ID)입니다.</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">userName</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>조회 할 유저의 ID</td>
</tr>
</tbody>
</table>


## Mutation
<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>authUserLogin</strong></td>
<td valign="top"><a href="#loginresponse">loginResponse</a></td>
<td>Auth유저에 대한 로그인 Mutation입니다.<br>
첫로그인 시도시 NotFound_User 에러코드 발생-> createAuthUser Mutation 진행 필요</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">token</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>각 플랫폼 별 토큰 값입니다. 유효성검사를 위해 필요합니다.</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">platform_type</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>플랫폼을 구별하기 위한 값입니다.</td>
</tr>    
<tr>
<td colspan="2" valign="top"><strong>createAuthUser</strong></td>
<td valign="top"><a href="#mutationresponse">MutationResponse</a></td>
<td>Auth유저에 한해 첫로그인 시도시 필요 입력에 대한 Mutation입니다. </td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">nickName</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>닉네임</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">avatar</td>
<td valign="top"><a href="#string">String</a></td>
<td>프로필사진</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">bio</td>
<td valign="top"><a href="#string">String</a></td>
<td>자기소개</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">platformType</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>플랫폼 구분 값</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">email</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>이메일</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>createUser</strong></td>
<td valign="top"><a href="#mutationresponse">MutationResponse</a></td>
<td>일반 유저생성에 대한 Mutation입니다.</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">bio</td>
<td valign="top"><a href="#string">String</a></td>
<td>자기소개</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">userName</td>
<td valign="top"><a href="#string">String!</a></td>
<td>ID</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">gender</td>
<td valign="top"><a href="#string">String</a></td>
<td>성별</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">ageRange</td>
<td valign="top"><a href="#string">String</a></td>
<td>나이대 Exam)10,20,30....</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">email</td>
<td valign="top"><a href="#string">String!</a>!</td>
<td>이메일->이메일 인증 필수</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">nickName</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>닉네임</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">avatar</td>
<td valign="top"><a href="#string">String</a></td>
<td>프로필 사진</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">password</td>
<td valign="top"><a href="#string">String!</a></td>
<td>패스워드</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>deleteUser</strong></td>
<td valign="top"><a href="#mutationresponse">MutationResponse</a></td>
<td>일반,Auth공통 Delete Mutation</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>editUser</strong></td>
<td valign="top"><a href="#mutationresponse">MutationResponse</a></td>
<td>유저 수정 Mutation</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">nickName</td>
<td valign="top"><a href="#string">String</a></td>
<td>닉네임</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">bio</td>
<td valign="top"><a href="#string">String</a></td>
<td>자기소개</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">avatar</td>
<td valign="top"><a href="#upload">Upload</a></td>
<td>프로필사진</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">password</td>
<td valign="top"><a href="#string">String</a></td>
<td>패스워드(plainText)</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">gender</td>
<td valign="top"><a href="#string">String</a></td>
<td>성별</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">ageRange</td>
<td valign="top"><a href="#string">String</a></td>
<td>나이대</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>passwordCheck</strong></td>
<td valign="top"><a href="#mutationresponse">MutationResponse</a></td>
<td>패스워드 유효성 검사에 대한 Mutation 입니다.</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">payload</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>사용자가 입력한 패스워드 값</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>userLogin</strong></td>
<td valign="top"><a href="#loginresponse">loginResponse</a></td>
<td>일반 유저 로그인에 대한 Mutation 입니다.</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">userName</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>유저ID</td>
</tr>
<tr>
<td colspan="2" align="right" valign="top">password</td>
<td valign="top"><a href="#string">String</a>!</td>
<td>패스워드</td>
</tr>
</tbody>
</table>


## Objects

### Comment

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>id</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>createdAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>updatedAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>payload</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>reviewId</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### HashTag

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>id</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>hashTag</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>createdAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>updatedAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
</tbody>
</table>

### MutationResponse

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>ok</strong></td>
<td valign="top"><a href="#boolean">Boolean</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>error</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### Place

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>id</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>createdAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>updatedAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>title</strong></td>
<td valign="top"><a href="#string">String</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>address</strong></td>
<td valign="top"><a href="#string">String</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>zipCode</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>x</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>y</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>category</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>userId</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>reviews</strong></td>
<td valign="top">[<a href="#review">Review</a>]</td>
<td></td>
</tr>
</tbody>
</table>

### Review

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>id</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>createdAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>updatedAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>title</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>content</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>upload</strong></td>
<td valign="top"><a href="#upload">Upload</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>userId</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>comments</strong></td>
<td valign="top">[<a href="#comment">Comment</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>suggestions</strong></td>
<td valign="top"><a href="#suggestion">Suggestion</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>placeId</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>hashtags</strong></td>
<td valign="top">[<a href="#hashtag">HashTag</a>]</td>
<td></td>
</tr>
</tbody>
</table>

### Suggestion

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>id</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>like</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>unLike</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>reviewId</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>userId</strong></td>
<td valign="top"><a href="#int">Int</a></td>
<td></td>
</tr>
</tbody>
</table>

### Token

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>accessToken</strong></td>
<td valign="top"><a href="#string">String</a>!</td>
<td>액세스토큰</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>refreshToken</strong></td>
<td valign="top"><a href="#string">String</a>!</td>
<td>리프레쉬토큰</td>
</tr>
</tbody>
</table>


### User

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>id</strong></td>
<td valign="top"><a href="#int">Int</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>userName</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>nickName</strong></td>
<td valign="top"><a href="#string">String</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>email</strong></td>
<td valign="top"><a href="#string">String</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>avatar</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>bio</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>gender</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>ageRanger</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>createdAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>updatedAt</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>reviews</strong></td>
<td valign="top">[<a href="#review">Review</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>places</strong></td>
<td valign="top">[<a href="#place">Place</a>]</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>platformType</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>suggestions</strong></td>
<td valign="top"><a href="#suggestion">Suggestion</a></td>
<td></td>
</tr>
</tbody>
</table>

### authResponse

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>ok</strong></td>
<td valign="top"><a href="#boolean">Boolean</a>!</td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>error</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>profile_image_url</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>nickname</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>gender</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>age_range</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td></td>
</tr>
</tbody>
</table>

### loginResponse

<table>
<thead>
<tr>
<th align="left">Field</th>
<th align="right">Argument</th>
<th align="left">Type</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2" valign="top"><strong>ok</strong></td>
<td valign="top"><a href="#boolean">Boolean</a></td>
<td>요청 성공여부</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>error</strong></td>
<td valign="top"><a href="#string">String</a></td>
<td>에러코드</td>
</tr>
<tr>
<td colspan="2" valign="top"><strong>token</strong></td>
<td valign="top"><a href="#token">Token</a></td>
<td>성공시 토큰 반환 값</td>
</tr>
</tbody>
</table>

