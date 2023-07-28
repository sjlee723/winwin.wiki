### Community
<br>
<details>
<summary>CommunityController.java</summary>
<div markdown="1">

```
@Controller
@RequestMapping("/community/*")
@RequiredArgsConstructor
public class CommunityController {
    private final CommunityService communityService;
    private final CommunityCommentService communityCommentService;
    private final CommunityFileService communityFileService;
    private final CommunityGoodService communityGoodService;
    private final CommunityCommentUdService communityCommentUdService;

    /**
     * 타임라인 목록
     * /community/list/all : 전체
     * /community/list/10 : 고등학생
     * /community/list/20 : 대학생
     * /community/list/30 : 직장인
     */
    @GetMapping("/list/{categoryTypeStr}")
    public String communityMainForm(@PathVariable("categoryTypeStr") String categoryTypeStr ,Model model, HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        if(userNumber != null){
            CommunityProfileVo communityProfileVo = communityService.selectUserProfile(userNumber);
            model.addAttribute("communityProfileVo", communityProfileVo);
        }
         model.addAttribute("categoryTypeStr", categoryTypeStr);
        System.out.println("------------------------------------");
        System.out.println(categoryTypeStr);
        System.out.println("------------------------------------");
        return "community/communityMain";
    }

    @GetMapping("/write")
    public String communityWriteForm(HttpServletRequest req, Model model) {
        Long userNumber = (Long) req.getSession().getAttribute("userNumber");
//        return userNumber == null ? "users/login" : "community/communityWrite";
        return "community/communityWrite";

    }

    @PostMapping("/write")
    public RedirectView communityWrite(CommunityDto communityDto, HttpServletRequest req, RedirectAttributes redirectAttributes,
                                       @RequestParam("communityFile") List<MultipartFile> files){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        communityDto.setUserNumber(userNumber);
        communityService.register(communityDto);
        redirectAttributes.addFlashAttribute("communityNumber", communityDto.getCommunityNumber());

        if(files != null){
            try {
                communityFileService.registerAndSaveFiles(files, communityDto.getCommunityNumber());
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
        return new RedirectView("/community/list/all");
    }

    @GetMapping("/read")
    public String communityReadForm(Long communityNumber, Model model, HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        CommunityVo communityVo = communityService.find(communityNumber);

        CommunityCommentVo communityCommentVo = new CommunityCommentVo();
        communityCommentVo.setSessionUserNumber(userNumber);
        communityCommentVo.setCommunityNumber(communityNumber);

        CommunityProfileVo communityProfileVo = communityService.selectUserProfile(communityVo.getUserNumber());
        model.addAttribute("communityProfileVo", communityProfileVo);

        List<CommunityCommentVo> communityCommentVoList = communityCommentService.findCommentUdList(communityCommentVo);

        List<CommunityFileDto> fileList =  communityFileService.findList(communityNumber);
        communityService.upHitCnt(communityNumber);
        int commentCnt = communityService.commentCnt(communityNumber);
        CommunityGoodVo communityGoodVo = new CommunityGoodVo();
        communityGoodVo.setCommunityNumber(communityNumber);
        communityGoodVo.setUserNumber(userNumber);
        Long likeStatus = communityGoodService.findLike(communityGoodVo);
        int likeCnt = communityGoodService.likeCnt(communityGoodVo);

        model.addAttribute("community", communityVo);
        model.addAttribute("commentList", communityCommentVoList);
        model.addAttribute("commentCnt", commentCnt);
        model.addAttribute("likeStatus", likeStatus);
        model.addAttribute("likeCnt", likeCnt);



        return "community/communityRead";
    }

    @GetMapping("/modify")
    public String modifyForm(Long communityNumber, Model model){
        CommunityVo communityVo = communityService.find(communityNumber);
        model.addAttribute("community", communityVo);
        return "community/communityModify";
    }

    @PostMapping("/modify")
    public RedirectView modify(CommunityDto communityDto, RedirectAttributes redirectAttributes,
                               @RequestParam("communityFile") List<MultipartFile> files){
        try {
            communityService.modify(communityDto, files);
        } catch (IOException e) {
            e.printStackTrace();
        }
        redirectAttributes.addAttribute("communityNumber", communityDto.getCommunityNumber());
        return new RedirectView("/community/read");
    }

    @GetMapping("/remove")
    public RedirectView remove(Long communityNumber, RedirectAttributes redirectAttributes){
        communityService.remove(communityNumber);
        return new RedirectView("/community/list/all");
    }

    @GetMapping("/qna")
    public String qna(){
        return "/qna/qna";
    }

    }

```

</div>
</details>


<details>
<summary>CommunityService.java</summary>
<div markdown="1">

```
@Service
@RequiredArgsConstructor
@Transactional
public class CommunityService {
    private final CommunityMapper communityMapper;
    private final CommunityFileService communityFileService;
    private final CommunityCommentService communityCommentService;
    private final CommunityCommentUdMapper communityCommentUdMapper;
    private final CommunityGoodMapper communityGoodMapper;

    public void register(CommunityDto communityDto){
        if (communityDto == null) {
            throw new IllegalArgumentException("게시판 정보가 없습니다.");
        }
        communityMapper.insert(communityDto);
    }

    public void remove(Long communityNumber){
        if (communityNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        communityCommentUdMapper.deleteForCommunity(communityNumber);
        communityGoodMapper.deleteForCommunity(communityNumber);
        communityFileService.remove(communityNumber);
        communityCommentService.deleteCommunity(communityNumber);
        communityMapper.delete(communityNumber);
    }

    public void modify(CommunityDto communityDto, List<MultipartFile> files) throws IOException{
        communityFileService.remove(communityDto.getCommunityNumber());
        communityFileService.registerAndSaveFiles(files, communityDto.getCommunityNumber());
        communityMapper.update(communityDto);
    }

    public void modify(CommunityDto communityDto ){
        if( communityDto == null){
            throw new IllegalArgumentException("게시물 수정 정보 누락");
        }
        communityMapper.update(communityDto);
    }

    public int upHitCnt(Long communityNumber) {
        if(communityNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        return communityMapper.upHit(communityNumber);
    }

    public int commentCnt(Long communityNumber){
        if(communityNumber == null){
            throw new IllegalArgumentException("댓글 번호 누락");
        }
        return communityMapper.commentCnt(communityNumber);
    }


    @Transactional(readOnly = true)
    public CommunityVo find(Long communityNumber){
        if(communityNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        return Optional.ofNullable(communityMapper.select(communityNumber))
                .orElseThrow(()->{throw new IllegalArgumentException("존재하지 않는 게시물 번호"); });
    }

    @Transactional(readOnly = true)
    public List<CommunityVo> findAll(CommunityVo communityVo){
        return communityMapper.selectAll(communityVo);
    }


    //    커뮤니티 프로필 조회
    public CommunityProfileVo selectUserProfile(Long userNumber){
        return communityMapper.selectUserProfile(userNumber);
    }

    //    커뮤니티 페이지 무한스크롤
    public List<CommunityVo> findListPage(CommunityVo communityVo){
        if(communityVo == null){
            throw new IllegalArgumentException("페이지 처리에 필요한 정보가 누락되었습니다.");
        }

        return communityMapper.selectScroll(communityVo);
    }

    //    커뮤니티 메인페이지 갯수 구하기
    public int findTotal(){

        return communityMapper.selectTotal();
    }


}

```

</div>
</details>
<details>
<summary>CommunityMapper(Interface)</summary>
<div markdown="1">

```
@Mapper
public interface CommunityMapper {
//    추가
    public void insert(CommunityDto communityDto);
//    삭제
    public void delete(Long communityNumber);
//    수정
    public void update(CommunityDto communityDto);
//    조회
    public CommunityVo select(Long communityNumber);
//    전체조회
    public List<CommunityVo> selectAll(CommunityVo communityVo);
//    조회수증가
    public int upHit(Long communityNumber);
//    댓글수조회
    public int commentCnt(Long communityNumber);
//    프로필조회
    public CommunityProfileVo selectUserProfile(Long userNumber);
//    페이지 무한스크롤
    List<CommunityVo> selectScroll(CommunityVo communityVo);
//    메인페이지 갯수 구하기
    int selectTotal();

}
```

</div>
</details>
<details>
<summary>CommunityMapper.xml</summary>
<div markdown="1">

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.winwin.mapper.board.CommunityMapper">

    <!-- 커뮤니티 게시글 작성 -->
    <insert id="insert">
        <selectKey keyProperty="communityNumber" order="BEFORE" resultType="long">
            SELECT SEQ_COMMUNITY.NEXTVAL FROM DUAL
        </selectKey>
        INSERT INTO COMMUNITY(COMMUNITY_NUMBER, COMMUNITY_TITLE, COMMUNITY_CONTENT, CATEGORY_NUMBER, USER_NUMBER)
        VALUES (#{communityNumber}, #{communityTitle}, #{communityContent}, #{categoryNumber}, #{userNumber})
    </insert>

    <!-- 커뮤니티 게시글 업데이트 -->
    <update id="update">
        UPDATE COMMUNITY
        SET COMMUNITY_TITLE = #{communityTitle} , COMMUNITY_CONTENT = #{communityContent}, COMMUNITY_DATE = SYSDATE
        WHERE COMMUNITY_NUMBER = #{communityNumber}
    </update>

    <!-- 커뮤니티 게시글 조회수 누적 & 카운트 -->
    <update id="upHit">
        UPDATE COMMUNITY
        SET COMMUNITY_CNT = COMMUNITY_CNT+1
        WHERE COMMUNITY_NUMBER = #{communityNumber}
    </update>

    <!-- 커뮤니티 댓글 카운트 -->
    <select id="commentCnt">
        SELECT COUNT(*)
        FROM COMMUNITY_COMMENT
        WHERE COMMUNITY_NUMBER = #{communityNumber}
    </select>

    <!-- 커뮤니티 게시글 삭제 -->
    <delete id="delete">
        DELETE FROM COMMUNITY
        WHERE COMMUNITY_NUMBER = #{communityNumber}
    </delete>

    <!-- 커뮤니티 게시글 조회 -->
    <select id="select" resultType="communityVo">
        SELECT C.COMMUNITY_NUMBER, C.COMMUNITY_CONTENT, C.COMMUNITY_TITLE, C.COMMUNITY_DATE
               , C.USER_NUMBER, C.COMMUNITY_CNT, U.USER_NICKNAME, U.USER_BELONG, U.USER_IDENTITY
        FROM COMMUNITY C JOIN WW_USER U
        ON C.USER_NUMBER = U.USER_NUMBER
        WHERE C.COMMUNITY_NUMBER = #{communityNumber}
    </select>

    <!-- 커뮤니티 게시글 리스트 조회 & 좋아요, 조회수 카운트 조회 -->
    <select id="selectAll" resultType="communityVo">
        SELECT (SELECT COUNT(*) FROM COMMUNITY_COMMENT WHERE COMMUNITY_COMMENT.COMMUNITY_NUMBER = C.COMMUNITY_NUMBER) AS COMMENT_CNT,
               (SELECT COUNT(*) FROM COMMUNITY_GOOD WHERE COMMUNITY_GOOD.COMMUNITY_NUMBER = C.COMMUNITY_NUMBER) AS LIKE_CNT
               ,C.COMMUNITY_NUMBER, C.COMMUNITY_TITLE, C.COMMUNITY_CONTENT, C.COMMUNITY_DATE, C.COMMUNITY_CNT, C.CATEGORY_NUMBER
             ,C.USER_NUMBER, T.CATEGORY_NAME
        FROM COMMUNITY C JOIN WW_USER U
        ON C.USER_NUMBER = U.USER_NUMBER
        JOIN COMMUNITY_CATEGORY T
        ON C.CATEGORY_NUMBER = T.CATEGORY_NUMBER
        <if test="categoryTypeStr != 'all'">
            AND C.CATEGORY_NUMBER = #{categoryNumber}
        </if>
        WHERE C.COMMUNITY_STATUS != '0'
        ORDER BY C.COMMUNITY_NUMBER DESC
    </select>

<!--    MC.CAREER_COMPANY, MC.CAREER_TITLE,  MC.CAREER_START_DATE,-->

    <!-- 커뮤니티(로그인시) 프로필 조회 -->
    <select id="selectUserProfile" resultType="CommunityProfileVo">
        SELECT P.PFP_SYSTEM_NAME, P.PFP_UUID, U.USER_NICKNAME, G.GRADE_NAME, U.USER_POSITION
        FROM WW_USER U
                 LEFT OUTER JOIN USER_PFP P
                                 ON U.USER_NUMBER = P.USER_NUMBER
                 LEFT OUTER JOIN MENTOR M
                                 ON U.USER_NUMBER = M.USER_NUMBER
                 LEFT OUTER JOIN GRADE G
                                 ON U.USER_GRADE = G.GRADE_NUMBER
        <if test="userNumber != null ">
            WHERE U.USER_NUMBER = #{userNumber}
        </if>
    </select>

    <!-- 커뮤니티 페이지 무한스크롤 -->
    <select id="selectScroll" resultType="communityVo">
        SELECT COMMUNITY_NUMBER, COMMUNITY_TITLE, COMMUNITY_CONTENT, COMMUNITY_DATE, USER_NUMBER, COMMUNITY_CNT, COMMENT_CNT, CATEGORY_NAME, LIKE_CNT
        FROM(
                SELECT ROWNUM RN, COMMUNITY_NUMBER, COMMUNITY_TITLE, COMMUNITY_CONTENT, COMMUNITY_DATE, USER_NUMBER,COMMENT_CNT, LIKE_CNT,
                       COMMUNITY_CNT, CATEGORY_NAME
                FROM(
                        SELECT
                               (SELECT COUNT(*) FROM COMMUNITY_COMMENT WHERE COMMUNITY_COMMENT.COMMUNITY_NUMBER = C.COMMUNITY_NUMBER) AS COMMENT_CNT,
                               (SELECT COUNT(*) FROM COMMUNITY_GOOD WHERE COMMUNITY_GOOD.COMMUNITY_NUMBER = C.COMMUNITY_NUMBER) AS LIKE_CNT,
                                C.COMMUNITY_NUMBER, C.COMMUNITY_TITLE, C.COMMUNITY_CONTENT, C.COMMUNITY_DATE, C.COMMUNITY_CNT, C.CATEGORY_NUMBER,
                                C.USER_NUMBER, T.CATEGORY_NAME
        FROM COMMUNITY C JOIN WW_USER U
        ON C.USER_NUMBER = U.USER_NUMBER
        JOIN COMMUNITY_CATEGORY T
        ON C.CATEGORY_NUMBER = T.CATEGORY_NUMBER
        WHERE C.COMMUNITY_STATUS != '0'
        <if test="categoryTypeStr != 'all'">
            AND C.CATEGORY_NUMBER = #{categoryNumber}
        </if>
        ORDER BY C.COMMUNITY_NUMBER DESC
                    )
        <![CDATA[
                WHERE ROWNUM <= #{page} * #{amount}
        ]]>
        )
        WHERE RN > ( #{page} - 1) * #{amount}
    </select>

    <!-- 커뮤니티 게시글 전체 카운트 -->
    <select id="selectTotal" resultType="_int">
        SELECT COUNT(COMMUNITY_NUMBER) FROM COMMUNITY
    </select>

</mapper>
```
</div>
</details>
<details>
<summary>CommunityCommentController.java</summary>
<div markdown="1">

```
@RestController
@RequiredArgsConstructor
@RequestMapping("/comments/*")
public class CommunityCommentController {
    private final CommunityCommentService communityCommentService;

    @PostMapping("/comment")
    public String commentRegister(@RequestBody CommunityCommentDto communityCommentDto, HttpServletRequest req){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        communityCommentDto.setUserNumber(userNumber);
        System.out.println(communityCommentDto);
        communityCommentService.register(communityCommentDto);
        return "작성 성공!";
    }

    @GetMapping("/list/{communityNumber}")
    public List<CommunityCommentVo> getCommentList(HttpServletRequest req,
                                                   @PathVariable("communityNumber") Long communityNumber){
        Long sessionUserNumber = (Long)req.getSession().getAttribute("userNumber");
        System.out.println("======================"+sessionUserNumber+"===============================");
        CommunityCommentVo communityCommentVo = new CommunityCommentVo();
        communityCommentVo.setSessionUserNumber(sessionUserNumber);
        communityCommentVo.setCommunityNumber(communityNumber);
        System.out.println("!@#$%^&*()"+communityCommentService.findCommentUdList(communityCommentVo));


        return communityCommentService.findCommentUdList(communityCommentVo);
    }

    @PatchMapping("/{commentNumber}")
    public void commentModify(@PathVariable("commentNumber") Long commentNumber, @RequestBody CommunityCommentDto communityCommentDto){
        communityCommentDto.setCommentNumber(commentNumber);
        communityCommentService.modify(communityCommentDto);
    }

    @GetMapping("/{commentNumber}")
    public CommunityCommentVo commentView(@PathVariable("commentNumber") Long commentNumber){
        return communityCommentService.findComment(commentNumber);
    }

    @DeleteMapping("/{commentNumber}")
    public void commentRemove(@PathVariable("commentNumber") Long commentNumber){
        communityCommentService.deleteCommentUd(commentNumber);
        communityCommentService.remove(commentNumber);
    }

}
```
</div>
</details>
<details>
<summary>CommunityCommentService.java</summary>
<div markdown="1">

```
@Service
@RequiredArgsConstructor
@Transactional
public class CommunityCommentService {
    private final CommunityCommentMapper communityCommentMapper;
    private final CommunityCommentUdMapper communityCommentUdMapper;

    public void register(CommunityCommentDto communityCommentDto){
        if (communityCommentDto == null) {
            throw new IllegalArgumentException("댓글 정보 누락");
        }
        communityCommentMapper.insert(communityCommentDto);
    }

    @Transactional(readOnly = true)
    public List<CommunityCommentVo> findList(Long communityNumber){
        if (communityNumber == null) {
            throw new IllegalArgumentException("댓글 번호 누락");
        }

        return communityCommentMapper.selectList(communityNumber);
    }

    @Transactional(readOnly = true)
    public CommunityCommentVo findComment(Long commentNumber){
        if (commentNumber == null) {
            throw new IllegalArgumentException("댓글 번호 누락");
        }
        return Optional.ofNullable(communityCommentMapper.select(commentNumber))
                .orElseThrow(()->{throw new IllegalArgumentException("존재하지 않는 댓글 번호");});
    }

    public void modify(CommunityCommentDto communityCommentDto){
        if (communityCommentDto == null) {
            throw new IllegalArgumentException("댓글 수정 정보 누락");
        }
        communityCommentMapper.update(communityCommentDto);
    }

    public void remove(Long commentNumber){
        if (commentNumber == null) {
            throw new IllegalArgumentException("댓글 번호 누락");
        }
        communityCommentMapper.delete(commentNumber);
    }


    public void deleteCommunity(Long communityNumber){
        if (communityNumber == null) {
            throw new IllegalArgumentException("게시글 번호 누락");
        }
        communityCommentMapper.deleteCommunity(communityNumber);
    }

    public List<CommunityCommentVo> findCommentUdList(CommunityCommentVo communityCommentVo) {
        if (communityCommentVo.getCommunityNumber() == null) {
            throw new IllegalArgumentException("글 번호 누락");
        }

        return communityCommentMapper.findCommentUdList(communityCommentVo);
    }

    public void deleteCommentUd(Long commentNumber){
        if (commentNumber == null) {
            throw new IllegalArgumentException("댓글 번호 누락");
        }
        communityCommentUdMapper.deleteCommentUd(commentNumber);
    }



}
```
</div>
</details>
<details>
<summary>CommunityCommentMapper(Interface)</summary>
<div markdown="1">

```
@Mapper
public interface CommunityCommentMapper {
    public void insert(CommunityCommentDto communityCommentDto);
    public List<CommunityCommentVo> selectList(Long communityNumber);
    public CommunityCommentVo select(Long commentNumber);
    public void update(CommunityCommentDto communityCommentDto);
    public void delete(Long commentNumber);
    public void deleteCommunity(Long communityNumber);
    List<CommunityCommentVo> findCommentUdList(CommunityCommentVo communityCommentVo);
```
</div>
</details>
<details>
<summary>CommunityCommentMapper.xml</summary>
<div markdown="1">

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.winwin.mapper.board.CommunityCommentMapper">

    <insert id="insert">
        <selectKey keyProperty="commentNumber" order="BEFORE" resultType="long">
            select SEQ_COMMUNITY_COMMENT.NEXTVAL from dual
        </selectKey>
        INSERT INTO COMMUNITY_COMMENT (COMMENT_NUMBER, COMMENT_CONTENT, COMMUNITY_NUMBER, USER_NUMBER)
        VALUES (#{commentNumber}, #{commentContent}, #{communityNumber}, #{userNumber})
    </insert>

    <select id="selectList" resultType="communityCommentVo">
        SELECT COMMENT_NUMBER, COMMENT_CONTENT, COMMENT_DATE, COMMUNITY_NUMBER, R.USER_NUMBER,
               USER_ID, USER_BELONG, P.PFP_SYSTEM_NAME, P.PFP_UUID
        FROM WW_USER U JOIN COMMUNITY_COMMENT R
        ON COMMUNITY_NUMBER = #{communityNumber} AND U.USER_NUMBER = R.USER_NUMBER
        LEFT OUTER JOIN USER_PFP P
        ON U.USER_NUMBER = P.USER_NUMBER
        WHERE R.community_comment_status != '0'
        ORDER BY COMMENT_NUMBER DESC
    </select>

    <select id="findCommentUdList" resultType="communityCommentVo">
        SELECT R.COMMENT_NUMBER, R.COMMENT_CONTENT, R.COMMENT_DATE, R.COMMUNITY_NUMBER, R.USER_NUMBER,
               U.USER_ID, U.USER_BELONG, P.PFP_SYSTEM_NAME, P.PFP_UUID, U.USER_NICKNAME, G.GRADE_NAME,
               NVL(CCU.UD_STATUS,'x') AS UD_STATUS
             ,(SELECT COUNT(UD_STATUS) FROM COMMUNITY_COMMENT_UD WHERE COMMUNITY_COMMENT_UD.COMMENT_NUMBER = R.COMMENT_NUMBER AND COMMUNITY_COMMENT_UD.UD_STATUS = 'u') AS UD_CNT
        FROM WW_USER U JOIN COMMUNITY_COMMENT R
        ON COMMUNITY_NUMBER = #{communityNumber} AND U.USER_NUMBER = R.USER_NUMBER
        LEFT OUTER JOIN COMMUNITY_COMMENT_UD CCU
        ON R.COMMENT_NUMBER = CCU.COMMENT_NUMBER
        <choose>
               <when test="sessionUserNumber == null">
                   AND CCU.USER_NUMBER  = -1
               </when>
               <otherwise>AND CCU.USER_NUMBER  = #{sessionUserNumber}</otherwise>
        </choose>
        LEFT OUTER JOIN USER_PFP P
        ON R.USER_NUMBER = P.USER_NUMBER
        LEFT OUTER JOIN GRADE G
        ON U.USER_GRADE = G.GRADE_NUMBER
        WHERE R.community_comment_status != '0'
        ORDER BY R.COMMENT_NUMBER DESC
    </select>

    <select id="select" resultType="communityCommentVo">
        SELECT COMMENT_NUMBER, COMMENT_CONTENT, COMMENT_DATE, COMMUNITY_NUMBER, R.USER_NUMBER,
               USER_ID
        FROM WW_USER U JOIN COMMUNITY_COMMENT R
        ON COMMENT_NUMBER = #{commentNumber} AND U.USER_NUMBER = R.USER_NUMBER
    </select>

    <update id="update">
        UPDATE COMMUNITY_COMMENT
        SET COMMENT_CONTENT = #{commentContent}, COMMENT_DATE = SYSDATE
        WHERE COMMENT_NUMBER = #{commentNumber}
    </update>
<!---->
    <delete id="delete">
        DELETE FROM COMMUNITY_COMMENT
        WHERE COMMENT_NUMBER = #{commentNumber}
    </delete>

    <!--    댓글 삭제(커뮤니티 삭제에서 사용)-->
    <delete id="deleteCommunity">
        DELETE FROM COMMUNITY_COMMENT
        WHERE COMMUNITY_NUMBER = #{communityNumber}
    </delete>

</mapper>
```
</div>
</details>


