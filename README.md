# DAO-Proposal-Voting-Contract
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/access/Ownable.sol";

contract SimpleDAO is Ownable {
    struct Proposal {
        string description;
        uint256 votesFor;
        uint256 votesAgainst;
        uint256 deadline;
        bool executed;
    }

    Proposal[] public proposals;
    mapping(address => uint256) public votingPower;
    mapping(uint256 => mapping(address => bool)) public hasVoted;

    event ProposalCreated(uint256 id, string description);
    event Voted(uint256 proposalId, address voter, bool support);

    constructor() Ownable(msg.sender) {}

    function createProposal(string memory desc, uint256 durationDays) external onlyOwner {
        proposals.push(Proposal({
            description: desc,
            votesFor: 0,
            votesAgainst: 0,
            deadline: block.timestamp + (durationDays * 1 days),
            executed: false
        }));
        emit ProposalCreated(proposals.length - 1, desc);
    }

    function vote(uint256 proposalId, bool support) external {
        require(proposalId < proposals.length, "Invalid proposal");
        Proposal storage p = proposals[proposalId];
        require(block.timestamp < p.deadline, "Voting ended");
        require(!hasVoted[proposalId][msg.sender], "Already voted");

        uint256 power = votingPower[msg.sender];
        require(power > 0, "No voting power");

        if (support) p.votesFor += power;
        else p.votesAgainst += power;

        hasVoted[proposalId][msg.sender] = true;
        emit Voted(proposalId, msg.sender, support);
    }

    function setVotingPower(address voter, uint256 power) external onlyOwner {
        votingPower[voter] = power;
    }
}
