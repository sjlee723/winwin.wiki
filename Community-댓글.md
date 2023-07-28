<details>
<summary>CommunityCommentController.java</summary>
<div markdown="1">
```
package com.example.winwin.controller.community;

import com.example.winwin.dto.board.CommunityCommentDto;
import com.example.winwin.service.board.CommunityCommentService;
import com.example.winwin.vo.board.CommunityCommentVo;
import lombok.RequiredArgsConstructor;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

import javax.servlet.http.HttpServletRequest;
import java.util.List;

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
package com.example.winwin.service.board;

import com.example.winwin.dto.board.CommunityCommentDto;
import com.example.winwin.mapper.board.CommunityCommentMapper;
import com.example.winwin.mapper.like.CommunityCommentUdMapper;
import com.example.winwin.vo.board.CommunityCommentVo;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Optional;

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
package com.example.winwin.mapper.board;

import com.example.winwin.dto.board.CommunityCommentDto;
import com.example.winwin.dto.board.CommunityDto;
import com.example.winwin.vo.board.CommunityCommentVo;
import com.example.winwin.vo.board.CommunityVo;
import org.apache.ibatis.annotations.Mapper;

import java.util.List;

@Mapper
public interface CommunityCommentMapper {
    public void insert(CommunityCommentDto communityCommentDto);
    public List<CommunityCommentVo> selectList(Long communityNumber);
    public CommunityCommentVo select(Long commentNumber);
    public void update(CommunityCommentDto communityCommentDto);
    public void delete(Long commentNumber);
    public void deleteCommunity(Long communityNumber);
    List<CommunityCommentVo> findCommentUdList(CommunityCommentVo communityCommentVo);
//    public String udCnt(Long userNumber, Long commentNumber);
}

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

<!--    <select id="udCnt" resultType="string">-->
<!--        select ud_status-->
<!--        from community_comment_ud-->
<!--        where user_number = #{userNumber} and comment_number = #{commentNumber}-->
<!--    </select>-->
<!--        <choose>-->
<!--            <when test="sessionUserNumber != null">-->
<!--                AND CCU.USER_NUMBER = #{sessionUserNumber}-->
<!--            </when>-->
<!--            <otherwise>-->
<!--                AND 1=0-->
<!--            </otherwise>-->
<!--        </choose>-->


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